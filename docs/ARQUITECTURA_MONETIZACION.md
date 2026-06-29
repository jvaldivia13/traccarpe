# Arquitectura Técnica para Monetización de Datos

## 1. NUEVAS TABLAS REQUERIDAS

### A. AGREGACIÓN DE POSICIONES (Tabla analítica)
```sql
CREATE TABLE TC_POSITIONS_HOURLY (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    hour_start TIMESTAMP,
    hour_end TIMESTAMP,
    group_id INT FK, -- Para agrupar por zona geográfica
    latitude_bucket DECIMAL(6,3), -- Redondeado a 0.1km
    longitude_bucket DECIMAL(6,3),
    
    -- Estadísticas
    vehicle_count INT,
    position_count INT,
    avg_speed FLOAT,
    max_speed FLOAT,
    min_speed FLOAT,
    avg_altitude FLOAT,
    
    -- Calidad de datos
    avg_accuracy FLOAT,
    gps_valid_pct DECIMAL(5,2),
    
    -- Comportamiento
    overspeeding_events INT,
    harsh_acceleration_events INT,
    harsh_braking_events INT,
    
    -- Fuel (si disponible)
    total_fuel_consumed FLOAT,
    avg_fuel_level FLOAT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY `unique_hour_zone` (hour_start, group_id, latitude_bucket, longitude_bucket)
);
```

### B. SCORES DE CONDUCCIÓN (Analytics)
```sql
CREATE TABLE TC_DRIVER_SAFETY_SCORE (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    device_id INT FK,
    score_date DATE,
    
    -- Score aggregado (0-100)
    overall_score INT,
    speed_compliance_score INT,
    acceleration_score INT,
    braking_score INT,
    idle_efficiency_score INT,
    
    -- Contadores
    total_trips INT,
    overspeeding_incidents INT,
    harsh_accelerations INT,
    harsh_brakings INT,
    total_distance_km FLOAT,
    
    -- Comparativa
    percentile_in_fleet INT,
    trend_vs_last_week DECIMAL(4,2),
    
    created_at TIMESTAMP,
    UNIQUE KEY `device_date` (device_id, score_date)
);
```

### C. MÉTRICAS DE FLOTA (Para Dashboard B2B)
```sql
CREATE TABLE TC_FLEET_METRICS (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    fleet_id INT FK (TC_GROUPS.id),
    metric_date DATE,
    
    -- Operacionales
    active_vehicles INT,
    total_distance_km FLOAT,
    total_fuel_consumed FLOAT,
    avg_fuel_efficiency FLOAT, -- km/litro
    
    -- Seguridad
    speeding_incidents INT,
    harsh_driving_events INT,
    accident_risk_score INT, -- 0-100
    
    -- Disponibilidad
    vehicle_utilization_pct DECIMAL(5,2),
    avg_hours_active FLOAT,
    
    -- Mantenimiento (predictivo)
    vehicles_needing_maintenance INT,
    predicted_failures INT,
    
    created_at TIMESTAMP,
    UNIQUE KEY `fleet_date` (fleet_id, metric_date)
);
```

### D. AUDITORIA DE ACCESO A DATOS (Compliance)
```sql
CREATE TABLE TC_DATA_ACCESS_LOG (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id INT FK,
    api_key VARCHAR(255), -- Para acceso programático
    
    -- Qué se accedió
    data_type ENUM('positions', 'events', 'aggregated', 'analytics'),
    device_id INT FK,
    fleet_id INT FK,
    
    -- Cuándo y cómo
    access_time TIMESTAMP,
    query_type ENUM('get', 'export', 'stream', 'api'),
    rows_accessed INT,
    
    -- Propósito declarado
    monetization_product VARCHAR(100),
    
    -- Compliance
    anonimized BOOLEAN,
    consent_token_id INT,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX `idx_user_time` (user_id, access_time),
    INDEX `idx_product_time` (monetization_product, access_time)
);
```

### E. CONSENTIMIENTO & PRIVACIDAD
```sql
CREATE TABLE TC_DATA_CONSENT (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id INT FK,
    device_id INT FK,
    
    -- Categorías de uso
    allow_analytics BOOLEAN DEFAULT FALSE,
    allow_insurance BOOLEAN DEFAULT FALSE,
    allow_traffic_data BOOLEAN DEFAULT FALSE,
    allow_competitive_intel BOOLEAN DEFAULT FALSE,
    allow_ml_training BOOLEAN DEFAULT FALSE,
    
    -- Timestamp
    consent_date TIMESTAMP,
    revocation_date TIMESTAMP,
    
    -- Auditoría
    consent_source VARCHAR(50), -- 'dashboard', 'api', 'bulk_import'
    ip_address VARCHAR(45),
    user_agent VARCHAR(255),
    
    UNIQUE KEY `user_device` (user_id, device_id)
);
```

---

## 2. VISTAS PARA CADA PRODUCTO

### Dashboard Analytics B2B
```sql
CREATE VIEW VW_FLEET_DASHBOARD AS
SELECT 
    fm.fleet_id,
    g.name as fleet_name,
    fm.metric_date,
    fm.active_vehicles,
    fm.total_distance_km,
    fm.total_fuel_consumed,
    fm.avg_fuel_efficiency,
    fm.vehicle_utilization_pct,
    fm.speeding_incidents,
    fm.harsh_driving_events,
    fm.accident_risk_score,
    COUNT(dss.id) as drivers_with_data,
    AVG(dss.overall_score) as avg_driver_score
FROM TC_FLEET_METRICS fm
JOIN TC_GROUPS g ON fm.fleet_id = g.id
LEFT JOIN TC_DRIVER_SAFETY_SCORE dss ON g.id = dss.device_id AND fm.metric_date = dss.score_date
WHERE fm.metric_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY fm.fleet_id, fm.metric_date;
```

### Tráfico Urbano (Anónimo)
```sql
CREATE VIEW VW_URBAN_TRAFFIC AS
SELECT 
    ph.hour_start,
    ph.latitude_bucket,
    ph.longitude_bucket,
    ph.vehicle_count,
    ph.avg_speed,
    CASE 
        WHEN ph.avg_speed < 10 THEN 'Congestionado'
        WHEN ph.avg_speed < 30 THEN 'Lento'
        WHEN ph.avg_speed < 60 THEN 'Normal'
        ELSE 'Fluido'
    END as traffic_condition,
    ph.position_count,
    ph.avg_accuracy
FROM TC_POSITIONS_HOURLY ph
WHERE ph.hour_start >= DATE_SUB(NOW(), INTERVAL 7 DAY)
    AND ph.vehicle_count >= 5  -- Mínimo para anonimizar
    AND ph.gps_valid_pct >= 80;
```

### ML Training Dataset
```sql
CREATE VIEW VW_ML_TRAINING_DATASET AS
SELECT 
    p.id,
    p.device_id,
    CONV(MD5(CONCAT(p.device_id, ':', p.server_time)), 16, 10) % 1000000 as device_hash,
    p.latitude,
    p.longitude,
    p.speed,
    p.course,
    p.accuracy,
    e.type as event_type,
    e.event_time,
    dss.overall_score as driver_safety_score,
    EXTRACT(HOUR FROM p.device_time) as hour_of_day,
    DAYOFWEEK(p.device_time) as day_of_week,
    p.altitude,
    p.satellites,
    p.rssi as signal_strength
FROM TC_POSITIONS p
LEFT JOIN TC_EVENTS e ON p.id = e.position_id
LEFT JOIN TC_DRIVER_SAFETY_SCORE dss ON p.device_id = dss.device_id 
    AND DATE(p.device_time) = dss.score_date
WHERE p.server_time >= DATE_SUB(NOW(), INTERVAL 12 MONTH)
    AND p.valid = TRUE
    AND dss.device_id IS NOT NULL;  -- Solo con consentimiento
```

---

## 3. APIS PARA MONETIZACION

### A. API Analytics B2B
```
POST /api/v1/analytics/fleet/{fleet_id}/summary
Query Parameters:
- from_date (YYYY-MM-DD)
- to_date (YYYY-MM-DD)
- include_drivers (boolean)
- include_fuel (boolean)

Response:
{
    "fleet_id": 123,
    "fleet_name": "Logística XYZ",
    "period": "2024-01-01 to 2024-01-31",
    "summary": {
        "active_vehicles": 45,
        "total_distance_km": 125000,
        "total_fuel_consumed": 12500,
        "fuel_efficiency_kml": 10.0,
        "vehicle_utilization_pct": 85.5,
        "speeding_incidents": 234,
        "accident_risk_score": 35
    },
    "drivers": [
        {
            "driver_id": "DRV001",
            "avg_score": 78,
            "trips_count": 45,
            "harsh_events": 12
        }
    ],
    "daily_trend": [
        {
            "date": "2024-01-01",
            "distance_km": 4000,
            "fuel_consumed": 400,
            "incidents": 10
        }
    ]
}
```

### B. API Tráfico Urbano (Público)
```
GET /api/v1/public/traffic/density

Query Parameters:
- lat_min, lat_max, lon_min, lon_max
- zoom_level (1-20) -- define granularidad agregación
- time_period (current | last_hour | last_day)

Response:
{
    "grid": [
        {
            "cell_id": "lat_10.5_lon_75.2",
            "center": {"lat": 10.52, "lon": 75.22},
            "vehicle_density": 45,  // vehículos en esta celda
            "avg_speed_kmh": 28,
            "traffic_condition": "congestionado",
            "confidence_score": 0.92
        }
    ],
    "generated_at": "2024-01-15T14:30:00Z"
}
```

### C. API Insurance UBI
```
POST /api/v1/insurance/rate-quote

Body:
{
    "device_id": "GPS-12345",
    "device_type": "commercial_vehicle",
    "period_days": 30
}

Response:
{
    "quote_id": "QUOTE-123-456",
    "base_rate": 100.00,
    "adjustment_factors": {
        "speeding_multiplier": 1.15,
        "harsh_driving_multiplier": 1.08,
        "night_driving_multiplier": 1.05
    },
    "final_premium": 128.50,
    "validity": "2024-02-15",
    "breakdown": {
        "speeding_incidents_pct": 12,
        "harsh_acceleration_events": 45,
        "avg_speed_over_limit": 8
    }
}
```

---

## 4. PIPELINE ETL PARA AGREGACIÓN

### Spark Job Diario (Python)
```python
# Archivo: jobs/daily_aggregation.py
from pyspark.sql import SparkSession
from datetime import datetime, timedelta

spark = SparkSession.builder.appName("TraccarAggregation").getOrCreate()

# 1. Cargar posiciones del último día
yesterday = (datetime.now() - timedelta(days=1)).date()
positions = spark.read.jdbc(
    url="jdbc:mysql://localhost:3306/traccar",
    table="tc_positions",
    properties={
        "user": "traccar",
        "password": "***",
        "driver": "com.mysql.cj.jdbc.Driver"
    }
).filter(f"DATE(server_time) = '{yesterday}'")

# 2. Agregar por hora y zona geográfica
from pyspark.sql.functions import (
    date_trunc, floor, col, avg, max, min, count,
    sum as spark_sum, approx_percentile
)

hourly_agg = positions.groupBy(
    date_trunc("hour", col("server_time")).alias("hour_start"),
    floor(col("latitude") * 10).cast("decimal(6,3)").alias("latitude_bucket"),
    floor(col("longitude") * 10).cast("decimal(6,3)").alias("longitude_bucket")
).agg(
    count("*").alias("position_count"),
    approx_percentile("speed", 0.5).alias("median_speed"),
    avg("speed").alias("avg_speed"),
    max("speed").alias("max_speed"),
    approx_percentile("accuracy", 0.75).alias("accuracy_p75")
)

# 3. Escribir a tabla analytíca
hourly_agg.write.mode("append").jdbc(
    url="jdbc:mysql://localhost:3306/traccar",
    table="tc_positions_hourly",
    mode="append",
    properties={
        "user": "traccar",
        "password": "***",
        "driver": "com.mysql.cj.jdbc.Driver"
    }
)

# 4. Calcular scores de conducción
from pyspark.ml.feature import StandardScaler
from pyspark.ml import Pipeline

events = spark.read.jdbc(...).filter(
    f"DATE(event_time) = '{yesterday}'"
)

# Contar eventos por tipo
driver_events = events.groupBy("device_id").pivot("type").count()

# Calcular score
driver_scores = driver_events.withColumn(
    "overall_score",
    100 - (
        (coalesce("deviceOverspeed", 0) * 5) +
        (coalesce("harsh_acceleration", 0) * 3) +
        (coalesce("harsh_braking", 0) * 3)
    )
).filter(col("overall_score") > 0).filter(col("overall_score") < 100)

driver_scores.write.mode("append").jdbc(...)

print(f"✓ Agregación completada para {yesterday}")
```

---

## 5. IMPLEMENTACIÓN DE ANONIMIZACIÓN

### Funciones de Anonimización
```java
// src/main/java/org/traccar/monetization/DataAnonymizer.java

public class DataAnonymizer {
    
    // Hasher de dispositivos
    public static String anonymizeDeviceId(long deviceId, String salt) {
        return DigestUtils.sha256Hex(deviceId + ":" + salt)
            .substring(0, 12);  // 12 caracteres = ~48 bits de entropía
    }
    
    // Geohashing: lat/lon → celda de 111m x 111m
    public static String geohash(double lat, double lon, int precision) {
        // precision=5 → celda de ~1.2km x 1.2km
        return Geohash.encode(lat, lon, precision);
    }
    
    // Redondeo temporal: timestamp → hora
    public static LocalDateTime truncToHour(LocalDateTime dt) {
        return dt.truncatedTo(ChronoUnit.HOURS);
    }
    
    // Agregación diferencial
    public static int addNoise(int value, int epsilon) {
        // Laplace noise para differential privacy
        double noise = Math.log(Math.random()) * epsilon;
        return Math.max(0, value + (int)noise);
    }
    
    // Validar consentimiento antes de exponer dato
    public static boolean canExposeData(
        long deviceId, 
        String dataType,
        MonetizationProduct product) {
        
        DataConsent consent = db.getConsent(deviceId);
        return consent != null && consent.isAllowedFor(product);
    }
}
```

---

## 6. TABLA DE RETENCIÓN DE DATOS

| Tabla | Retención | Razón |
|-------|-----------|-------|
| `tc_positions` | 1 año | Raw data sin monetizar |
| `tc_positions_hourly` | 3 años | Suficiente para análisis históricos |
| `tc_driver_safety_score` | Permanente | Referencia para benchmarking |
| `tc_fleet_metrics` | 2 años | KPIs agregados |
| `tc_data_access_log` | 2 años | Requerimiento legal (auditoría) |
| `tc_positions_ml_export` | Según producto | Cumplimiento GDPR |

**Script de Limpieza Automática:**
```sql
-- Ejecutar nightly
DELETE FROM tc_positions 
WHERE server_time < DATE_SUB(NOW(), INTERVAL 1 YEAR) 
    AND NOT EXISTS (
        SELECT 1 FROM tc_data_access_log dal 
        WHERE dal.device_id = tc_positions.device_id
    );
```

---

## 7. FLUJO DE ACTIVACIÓN DE MONETIZACIÓN

```
┌─────────────────────┐
│   Cliente Nuevo     │
└──────────┬──────────┘
           │
           ▼
┌──────────────────────────────────────┐
│ 1. Crear TC_DATA_CONSENT record      │
│    - allow_analytics = TRUE          │
│    - other permisos = default FALSE  │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│ 2. Generar API KEY para monetización │
│    - Scope: read:analytics           │
│    - Rate limit: 1000 req/min        │
│    - Data access: only aggregated    │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│ 3. Provisión en Vista Analítica      │
│    - Crear entrada en dashboard      │
│    - Calcular scores iniciales       │
└──────────┬───────────────────────────┘
           │
           ▼
┌──────────────────────────────────────┐
│ 4. Log de Acceso Activado            │
│    - Toda lectura → TC_DATA_ACCESS   │
│    - Auditable por GDPRware          │
└──────────────────────────────────────┘
```

---

## 8. TESTING DE DATOS MONETIZABLES

### Unit Tests
```java
@Test
public void testDataAnonymization() {
    // Verificar que deviceId es completamente hasheado
    String anonymized = DataAnonymizer.anonymizeDeviceId(12345, "salt");
    assertNotEquals(anonymized, "12345");
    assertEquals(anonymized.length(), 12);
    
    // Verificar determinismo (mismo input = mismo output)
    assertEquals(
        DataAnonymizer.anonymizeDeviceId(12345, "salt"),
        DataAnonymizer.anonymizeDeviceId(12345, "salt")
    );
}

@Test
public void testConsentValidation() {
    DataConsent consent = new DataConsent()
        .setAllowAnalytics(true)
        .setAllowInsurance(false);
    
    assertTrue(consent.isAllowedFor(MonetizationProduct.ANALYTICS));
    assertFalse(consent.isAllowedFor(MonetizationProduct.INSURANCE_UBI));
}

@Test
public void testAggregationAccuracy() {
    // Verificar que agregación preserva datos válidos
    List<Position> positions = generateTestData(1000);
    AggregationResult agg = aggregateHourly(positions);
    
    // Contar manuales
    int manualCount = positions.stream()
        .filter(p -> p.isValid())
        .count();
    
    assertEquals(agg.positionCount, manualCount);
}
```

---

## 9. MONITOREO & ALERTAS

```yaml
# prometheus/alerting.yml
alerts:
  - name: DifferentialPrivacyViolation
    condition: epsilon < 0.1  # Privacy parameter too loose
    action: page_oncall
    
  - name: UnauthorizedDataAccess
    condition: |
      api_key_scope NOT IN ['read:analytics', 'read:public']
      AND endpoint IN ['/v1/positions/individual', '/v1/drivers/personal']
    action: revoke_api_key
    
  - name: ConsentNotFound
    condition: device_id NOT IN tc_data_consent
    action: quarantine_from_monetization
```

---

## CHECKLIST DE IMPLEMENTACIÓN

- [ ] Crear tablas TC_POSITIONS_HOURLY, TC_DRIVER_SAFETY_SCORE, TC_DATA_ACCESS_LOG
- [ ] Implementar DataAnonymizer con hashing + geohashing
- [ ] Desarrollar ETL Spark para agregación diaria
- [ ] Crear vistas para cada producto (Analytics, Traffic, ML)
- [ ] Implementar APIs REST con rate limiting
- [ ] Configurar TC_DATA_CONSENT + validaciones
- [ ] Agregar auditoría a TC_DATA_ACCESS_LOG
- [ ] Setup Prometheus + alertas de compliance
- [ ] Testing: unit + integration + privacy
- [ ] Legal review de términos de datos
- [ ] Documentación de privacidad del cliente
- [ ] Load test APIs con tráfico proyectado
