# Variables Explotables por Caso de Negocio + Hábitos Conductuales

## PARTE 1: MAPEO DE VARIABLES → PRODUCTOS

---

## 🎯 CASO 1: ANALYTICS B2B (Dashboard de Flota)

### Variables Primarias Capturadas

```
TABLA: TC_POSITIONS
├─ Geoespaciales
│  ├─ latitude, longitude (precisión ~5m)
│  ├─ accuracy (HDOP/VDOP/PDOP)
│  ├─ address (geocodificación inversa)
│  ├─ altitude
│  └─ server_time, device_time, fix_time
│
├─ Velocidad
│  ├─ speed (km/h, actualizado cada posición)
│  ├─ course (dirección del movimiento, 0-360°)
│  └─ motion (booleano: se está moviendo?)
│
├─ Consumo Energético
│  ├─ battery (voltios)
│  ├─ battery_level (%)
│  ├─ power (estado de alimentación)
│  └─ charge (si está cargando)
│
└─ Combustible
   ├─ fuel_level (%)
   ├─ fuel (litros)
   ├─ fuel_consumed (consumo acumulado)
   └─ fuel_consumption (litros/hora)

TABLA: TC_EVENTS
├─ deviceMoving / deviceStopped (timestamp)
├─ ignitionOn / ignitionOff (horario de trabajo)
├─ deviceFuelDrop (consumo anómalo)
└─ (otros eventos relevantes)

TABLA: TC_DEVICES
├─ model (tipo vehículo)
├─ category (clasificación: delivery, taxi, etc)
├─ phone (SIM del dispositivo)
└─ attributes (JSON: VIN, placa, etc)
```

### KPIs Calculables (Agregación Diaria)

```python
# Pseudocódigo de cálculo

# 1. EFICIENCIA OPERATIVA
total_distance_km = SUM(position.distance_delta)  # Δ entre posiciones
total_hours_worked = COUNT(DISTINCT DAY) * hours_ignition_on
avg_speed = AVG(speed) WHERE speed > 0
max_speed = MAX(speed)
fuel_efficiency_kml = total_distance_km / total_fuel_consumed

# 2. UTILIZACIÓN DE FLOTA
vehicles_active_pct = COUNT(DISTINCT vehicle_id WITH movement) / total_vehicles
idle_time_pct = SUM(stopped_duration) / total_working_hours
distance_per_hour = total_distance_km / total_hours_worked

# 3. CONSUMO
total_fuel_consumed_liters = SUM(fuel_consumed)
fuel_cost = total_fuel_consumed_liters * price_per_liter
cost_per_km = fuel_cost / total_distance_km

# 4. MANTENIMIENTO PREDICTIVO
total_odometer_km = MAX(odometer_reading)
km_since_maintenance = total_odometer_km - last_maintenance_km
maintenance_alert = IF(km_since_maintenance > threshold) THEN TRUE

# 5. VIAJES
num_trips = COUNT(DISTINCT ignition_on_to_off_cycle)
avg_trip_distance = total_distance_km / num_trips
avg_trip_duration = total_hours_worked / num_trips
```

### Dashboard Típico (Para Cliente)
```
┌─ RESUMEN FLOTA (Hoy)
│  Total vehículos: 45
│  Activos: 38 (84%)
│  Distancia: 2,340 km
│  Combustible: 245 L
│  Eficiencia: 9.55 km/L
│  Costo estimado: $1,225
│
├─ RANKING DE VEHÍCULOS (por eficiencia)
│  1. VEH-001: 11.2 km/L ✓
│  2. VEH-034: 10.8 km/L ✓
│  ...
│  44. VEH-012: 7.1 km/L ⚠️
│
├─ ANOMALÍAS
│  VEH-028: Exceso velocidad 12 veces hoy
│  VEH-015: Consumo 40% arriba de promedio (fuga?)
│  VEH-042: Inactividad 3 horas (¿falla?)
│
└─ TENDENCIA (Últimos 30 días)
   Combustible: ↑ 3% (peor)
   Eficiencia: ↓ 2% (mejor)
   Utilización: → (estable)
```

### Granularidad de Datos para Monetizar

```
NIVEL 1 - Real Time (Streaming)
├─ Posición actual + últimas 5 posiciones
├─ Velocidad instantánea
├─ Estado del vehículo (online/offline)
└─ Precio: Incluido en dashboard

NIVEL 2 - Agregación Horaria
├─ Distancia por hora
├─ Consumo por hora
├─ Paradas/arranques por hora
└─ Precio: Incluido en dashboard

NIVEL 3 - Agregación Diaria
├─ Todo lo anterior + comparativa vs promedio
├─ Score de eficiencia (0-100)
├─ Predicción de anomalías
└─ Precio: $200-300/mes

NIVEL 4 - Análisis Histórico (30-90 días)
├─ Trends de consumo
├─ Benchmarking vs flota
├─ Recomendaciones de mantenimiento
└─ Precio: +$100-150/mes (premium)
```

---

## 🎯 CASO 2: SEGUROS UBI (Usage-Based Insurance)

### Variables Críticas para Riesgo

```
COMPORTAMIENTO DE RIESGO:
┌────────────────────────────────────────────────────────────┐
│ 1. VELOCIDAD (Muy Importante)                              │
│    ├─ Max speed reached (km/h)                             │
│    ├─ % de tiempo sobre límite legal (ej: >60 en zona 50) │
│    ├─ Velocidad promedio                                   │
│    ├─ Aceleraciones > 3 m/s² (aceleración agresiva)       │
│    └─ Impact: Correlaciona con accidentes R² = 0.72       │
│                                                             │
│ 2. ACELERACIÓN/FRENADO (Importante)                        │
│    ├─ G-sensor: lecturas > 0.4G (aceleración brusca)      │
│    ├─ Count de eventos harsh_acceleration/jour            │
│    ├─ Count de eventos harsh_braking/jour                 │
│    ├─ Tiempo de respuesta a cambios de velocidad          │
│    └─ Impact: Indica estrés + manejo agresivo             │
│                                                             │
│ 3. HORARIOS DE CONDUCCIÓN (Moderado)                       │
│    ├─ % de km nocturnos (22:00-06:00)                     │
│    ├─ % de km en madrugada (02:00-05:00)                  │
│    ├─ Duración de viajes continuos (sin parada)           │
│    ├─ Total horas de conducción por semana                │
│    └─ Impact: Conducción nocturna = 3x más accidentes     │
│                                                             │
│ 4. COMPORTAMIENTO EN PARADAS (Moderado)                    │
│    ├─ % tiempo detenido vs movimiento                     │
│    ├─ Patrones de parada (planificadas vs frenadas)       │
│    ├─ Tiempo de respuesta: luz roja a movimiento          │
│    └─ Impact: Paradas suaves = manejo defensivo           │
│                                                             │
│ 5. CONSISTENCIA (Bajo pero importante)                     │
│    ├─ Varianza de velocidad día a día                     │
│    ├─ Varianza de aceleración día a día                   │
│    ├─ Cambios abruptos en estilo de conducción            │
│    └─ Impact: Inconsistencia = menor predicción           │
└────────────────────────────────────────────────────────────┘
```

### SCORING ENGINE para UBI

```python
# Modelo de Risk Score (0-100, donde 100 = riesgo máximo)

def calculate_ubi_score(device_data_30days):
    
    # SUBCOMPONENTES
    speed_score = calculate_speed_risk(
        max_speed=95,           # máx alcanzado
        pct_over_limit=12,      # % tiempo sobre límite
        legal_limit=60          # límite zona
    )  # → 0-35 puntos
    
    acceleration_score = calculate_acceleration_risk(
        harsh_accel_events=45,  # > 0.4G
        harsh_brake_events=32,
        avg_decel_rate=0.35     # m/s²
    )  # → 0-25 puntos
    
    time_score = calculate_time_risk(
        pct_night_km=18,        # % km entre 22-06
        pct_early_morning=8,    # % km entre 02-05
        max_continuous_hours=5.5
    )  # → 0-20 puntos
    
    consistency_score = calculate_consistency(
        std_dev_speed=12,       # desviación estándar
        std_dev_accel=0.08,
        trend_change=0.15       # cambio en últimas 2 semanas
    )  # → 0-15 puntos
    
    # COMPOSICIÓN FINAL
    total_risk = (
        speed_score * 0.45 +        # 45% del peso
        acceleration_score * 0.25 + # 25% del peso
        time_score * 0.20 +         # 20% del peso
        consistency_score * 0.10    # 10% del peso
    )  # → 0-100
    
    # CONVERSIÓN A PRIMA
    base_premium = 100  # % respecto prima base
    risk_multiplier = 0.8 + (total_risk / 100) * 0.4  # 0.8-1.2x
    final_premium = base_premium * risk_multiplier
    
    return {
        "overall_score": round(total_risk, 1),
        "components": {
            "speed": speed_score,
            "acceleration": acceleration_score,
            "timing": time_score,
            "consistency": consistency_score
        },
        "premium_adjustment": f"{(risk_multiplier - 1) * 100:+.1f}%",
        "percentile": percentile_in_database,  # vs otros conductores
        "recommendation": "safe" if total_risk < 30 else "caution" if total_risk < 70 else "high_risk"
    }
```

### Ejemplo Real: Simulación de 3 Conductores

```
CONDUCTOR A: Juan (Riesgo Bajo)
├─ Max speed: 78 km/h (límite 80)
├─ Harsh events: 3/mes
├─ Night driving: 2%
├─ Consistency: Alta (σ = 3)
├─ Score: 22/100 ✓ GREEN
├─ Premium: -15% (más barato)
└─ Descripción: "Manejo defensivo, cumple velocidad"

CONDUCTOR B: María (Riesgo Medio)
├─ Max speed: 95 km/h (límite 80)
├─ Harsh events: 18/mes
├─ Night driving: 8%
├─ Consistency: Media (σ = 7)
├─ Score: 58/100 ⚠️ YELLOW
├─ Premium: Neutral (precio normal)
└─ Descripción: "Manejo agresivo ocasional"

CONDUCTOR C: Pedro (Riesgo Alto)
├─ Max speed: 120 km/h (límite 80)
├─ Harsh events: 65/mes
├─ Night driving: 25%
├─ Consistency: Baja (σ = 18)
├─ Score: 89/100 🔴 RED
├─ Premium: +35% (más caro)
└─ Descripción: "Manejo muy peligroso, conducción nocturna frecuente"
```

### Datos Exportables a Asegurador

```json
{
  "policy_period": "2024-01-01 to 2024-01-31",
  "vehicle_id": "VEH-12345",
  "driver_id": "DRV-789",
  "metrics": {
    "distance_km": 4250,
    "driving_hours": 142,
    "trips": 47,
    "harsh_acceleration_events": 12,
    "harsh_braking_events": 8,
    "overspeeding_events": 15,
    "night_driving_km": 680,
    "night_driving_pct": 16,
    "max_speed_kmh": 105,
    "avg_speed_kmh": 52,
    "acceleration_score": 18,
    "braking_score": 15,
    "speed_compliance_score": 28,
    "temporal_risk_score": 16,
    "consistency_variance": 0.12,
    "overall_risk_score": 62,
    "estimated_premium_adjustment": 0.18
  },
  "risk_profile": "moderate_risk",
  "recommendation": "Monitor - potential for improvement in speeding compliance",
  "data_quality": {
    "coverage_pct": 98.5,
    "valid_positions": 142340,
    "gaps_in_data": 2
  }
}
```

---

## 🎯 CASO 3: TRÁFICO URBANO AGREGADO

### Variables que se Pueden Exponer (Anonimizadas)

```
NIVEL DE AGREGACIÓN: Celda 1km² × Hora

┌─────────────────────────────────────┐
│ UBICACIÓN                           │
├─────────────────────────────────────┤
│ Cell ID: "LAT-10.5_LON-75.2"       │
│ Center: (10.52, 75.22)              │
│ Grid size: 1km × 1km                │
│ (No se expone lat/lon exacto)       │
└─────────────────────────────────────┘

DATOS PERMITIDOS EXPONER:
┌─────────────────────────────────────┐
│ Densidad de Vehículos               │
├─────────────────────────────────────┤
│ vehicle_count: 45                   │
│ (Número de vehículos únicos)        │
│ unique_devices_count: 45            │
│ (Mínimo n>=5 para privacidad)       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Velocidad Agregada                  │
├─────────────────────────────────────┤
│ avg_speed_kmh: 28.5                 │
│ median_speed_kmh: 27                │
│ p25_speed_kmh: 12                   │
│ p75_speed_kmh: 45                   │
│ (No se expone: speed de vehículos   │
│  individuales o trayectorias)       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Calidad de Datos                    │
├─────────────────────────────────────┤
│ gps_accuracy_avg_m: 8.5             │
│ valid_positions_pct: 92%            │
│ confidence_score: 0.92              │
│ (Indica qué tan confiable es)       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Condición del Tráfico               │
├─────────────────────────────────────┤
│ condition: "congestionado"          │
│ (Basado en speed vs velocidad ideal)│
│ congestion_index: 0.35              │
│ (0=fluido, 1=totalmente parado)     │
└─────────────────────────────────────┘
```

### Fórmula de Condición de Tráfico

```python
def calculate_traffic_condition(avg_speed, speed_free_flow, speed_limited):
    """
    speed_free_flow: velocidad ideal sin congestión (ej: 60 km/h)
    speed_limited: límite legal de zona (ej: 50 km/h)
    """
    
    # Métrica estándar de ingeniería de tráfico
    congestion_index = 1 - (avg_speed / speed_free_flow)
    
    # Clasificación
    if avg_speed >= speed_free_flow * 0.9:
        condition = "fluido"
    elif avg_speed >= speed_free_flow * 0.7:
        condition = "normal"
    elif avg_speed >= speed_free_flow * 0.4:
        condition = "lento"
    else:
        condition = "congestionado"
    
    return {
        "condition": condition,
        "congestion_index": round(congestion_index, 2),
        "estimated_delay_min": round((60 / avg_speed - 60 / speed_free_flow) * distance_km)
    }

# EJEMPLO
# avg_speed=28 km/h, free_flow=60 km/h
# → congestion_index = 1 - (28/60) = 0.53
# → condition = "lento"
```

### API Response Típica

```json
{
  "timestamp": "2024-06-15T14:30:00Z",
  "grid_cells": [
    {
      "cell_id": "LAT-10.5_LON-75.2",
      "center_lat": 10.52,
      "center_lon": 75.22,
      "vehicle_count": 45,
      "avg_speed_kmh": 28.5,
      "median_speed_kmh": 27,
      "traffic_condition": "lento",
      "congestion_index": 0.53,
      "confidence_score": 0.94,
      "timestamp_local": "2024-06-15 09:30:00 (Lima)"
    },
    {
      "cell_id": "LAT-10.5_LON-75.3",
      "center_lat": 10.52,
      "center_lon": 75.32,
      "vehicle_count": 8,
      "avg_speed_kmh": 52,
      "median_speed_kmh": 50,
      "traffic_condition": "normal",
      "congestion_index": 0.13,
      "confidence_score": 0.78
    }
  ],
  "generated_at": "2024-06-15T14:32:00Z",
  "note": "Data anonymized and aggregated. Minimum 5 vehicles per cell for privacy."
}
```

---

## 🎯 CASO 4: COMPETITIVE INTELLIGENCE (Anonimizado)

### Variables que se Pueden Rastrear

```
PARA COMPETENCIA (Sin identificar):
┌─────────────────────────────────────────────────────────┐
│ 1. RUTAS DETECTADAS                                     │
├─────────────────────────────────────────────────────────┤
│ • Origen/destino más frecuentes (sin domicilios reales) │
│ • Horarios de operación (6am-10pm típico)               │
│ • Patrones de cobertura geográfica (norte/sur)         │
│ • Frecuencia de visitas (A cada 2 días vs semanal)     │
│ • Competidor detectado: "Flota Roja" con ruta Lima→Callao
│                                                          │
│ 2. TAMAÑO DE FLOTA                                      │
├─────────────────────────────────────────────────────────┤
│ • Conteo de vehículos únicos operativos                 │
│ • Crecimiento mes-a-mes (¿está escalando?)             │
│ • Horas pico (15 activos a las 10am, 8 a las 6pm)     │
│ • Rotación de vehículos (¿mantenimiento? ¿paros?)     │
│ • Competidor "Verde" parece tener 120-150 vehículos    │
│                                                          │
│ 3. EFICIENCIA OPERATIVA                                 │
├─────────────────────────────────────────────────────────┤
│ • Distancia promedio por viaje                          │
│ • Tiempo promedio por viaje                             │
│ • Utilización de flota (% tiempo activo)               │
│ • Velocidad promedio (indica congestión o prisa)       │
│ • "Azul" promedia 45 km/h (zona urbana), "Rojo" 65 km/h
│                                                          │
│ 4. EXPANSIÓN GEOGRÁFICA                                 │
├─────────────────────────────────────────────────────────┤
│ • Zonas nuevas donde empezó a operar                    │
│ • Patrón de expansión (crecimiento orgánico vs brusco)  │
│ • Abandonos de zonas (¿retirada estratégica?)          │
│ • "Verde" entró a zona sur hace 3 meses, ahora 40% ops │
│                                                          │
│ 5. CAMBIOS EN OPERACIONES                               │
├─────────────────────────────────────────────────────────┤
│ • Cambios en horarios (24/7 vs 9-5)                    │
│ • Cambios en rutas (nueva zona = nuevo mercado?)        │
│ • Cambios en frecuencia (reducción = problemas)         │
│ • "Rojo" aumentó actividad nocturna 40% últimas 2 sem   │
└─────────────────────────────────────────────────────────┘
```

### Reporte Competitive Intelligence

```
REPORTE SECRETO: Análisis de Competencia
Período: Mayo 2024

COMPETIDOR: Logística Express (Flota "Azul")
├─ Vehículos activos: 87 ± 5
├─ Crecimiento: +8% mes-a-mes
├─ Cobertura: Lima, Callao, Ate
├─ Horarios: Lunes-Sábado 6am-10pm
├─ Distancia promedio: 32 km/viaje
├─ Velocidad promedio: 28 km/h (congestión)
├─ Utilización: 73% (paradas frecuentes)
├─ Patrón: Distribución urbana corta
└─ Conclusión: Compiten en entrega urbana. 
              Tiempos lentos → Oportunidad en urgentes?

COMPETIDOR: Transportes Pacífico (Flota "Rojo")
├─ Vehículos activos: 145 ± 10
├─ Crecimiento: +15% mes-a-mes (AGGRESSIVE)
├─ Cobertura: Lima, Callao, Ate, Ancón, Cañete (EXPANSIÓN)
├─ Horarios: 24/7 operación (CAMBIO RECIENTE)
├─ Distancia promedio: 85 km/viaje
├─ Velocidad promedio: 55 km/h (rutas más largas)
├─ Utilización: 82% (más eficiente)
├─ Patrón: Distribución regional, mayor cobertura
└─ Conclusión: AMENAZA. Expandiendo agresivamente.
              Entrando a zonas nuestras.
              Necesitamos reaccionar rápido.

COMPETIDOR: Pick Express (Flota "Verde")
├─ Vehículos activos: 32 (PEQUEÑO)
├─ Crecimiento: +3% mes-a-mes (LENTO)
├─ Cobertura: Solo Lima centro
├─ Horarios: Lunes-Viernes 7am-6pm (LIMITADO)
├─ Distancia promedio: 8 km/viaje (MICRO ENTREGAS)
├─ Velocidad promedio: 18 km/h (zona muy congestionada)
├─ Utilización: 65%
├─ Patrón: Nicho de ultra-corta distancia
└─ Conclusión: No es amenaza inmediata.
              Nicho diferente (last-50m).
```

---

## PARTE 2: HÁBITOS CONDUCTUALES - ANÁLISIS PROFUNDO

---

## 🚗 ¿QUÉ SON LOS HÁBITOS CONDUCTUALES?

### Definición Técnica

```
Hábitos Conductuales = Patrones reproducibles en cómo un conductor
                       opera un vehículo en términos de:
                       
                       1. Velocidad (agresiva vs cautelosa)
                       2. Aceleración (suave vs brusca)
                       3. Frenado (anticipado vs de emergencia)
                       4. Tiempos (activo en horas pico vs valle)
                       5. Rutas (predictible vs variable)
                       6. Energía (constante vs agotado)
```

### Cómo se Capturan en Traccar

```
EVENTO DE CAPTURA EN TIEMPO REAL:

Posición 1: t=14:30:00, lat=10.5, lon=75.2, speed=0 km/h
Posición 2: t=14:30:01, lat=10.50001, lon=75.20001, speed=45 km/h
                                     ↓
            CÁLCULO INSTANTÁNEO DE ACELERACIÓN
            Δspeed = 45 - 0 = 45 km/h
            Δtime = 1 segundo
            acceleration = 45 km/h / 1s = 45 km/h/s = 12.5 m/s²
                                                          ↓
                          ¡EXCEPTO LÍMITE! (típ. 0.4 m/s²)
                                                          ↓
            EVENT: harsh_acceleration
            → Se almacena en TC_EVENTS
            → Atributos: timestamp, device_id, G-force calculado
            
Esto se repite 60 veces por minuto (1 posición/segundo)
→ 3600 eventos potenciales por hora
→ 86400 posibles eventos por día

PATRONES DE MILES DE EVENTOS = HÁBITOS
```

### Variables que Revelan Hábitos

```
┌────────────────────────────────────────────────────────────────┐
│ HÁBITO: "CONDUCCIÓN AGRESIVA"                                  │
├────────────────────────────────────────────────────────────────┤
│ Indicadores:                                                    │
│ • Aceleración > 0.4 m/s² (G-sensor: > 0.04G)                  │
│ • Frenada > 0.5 m/s² (desaceleración)                          │
│ • Cambios de velocidad rápidos (40 a 5 km/h en <3 seg)        │
│ • Oscilaciones de speed (sin mantener constante)              │
│ • Giros a alta velocidad (speed > 50 km/h + curve)            │
│                                                                 │
│ Impacto:                                                        │
│ • +30% mayor consumo de combustible                            │
│ • +25% desgaste de frenos                                      │
│ • +40% mayor riesgo de accidente                               │
│ • Asegurador: +25% prima                                       │
│                                                                 │
│ Detección en Traccar:                                           │
│   IF (acceleration > 0.4 OR deceleration > 0.5) THEN          │
│      harsh_event = true                                        │
│      attributes = {g_force: 0.45, timestamp, location}         │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ HÁBITO: "EXCESO DE VELOCIDAD"                                  │
├────────────────────────────────────────────────────────────────┤
│ Indicadores:                                                    │
│ • Speed > límite legal de zona                                 │
│ • Frecuencia de violación (% de tiempo sobre límite)           │
│ • Magnitud de violación (cuánto se excede)                     │
│ • Patrón: ¿consuetudinario o esporádico?                      │
│                                                                 │
│ Impacto:                                                        │
│ • 60 km/h en zona 50 = +11% riesgo accidente                   │
│ • 80 km/h en zona 50 = +50% riesgo accidente                   │
│ • Tiempo de reacción: reduce de 0.9s a 0.5s                   │
│ • Asegurador: +20-50% prima                                    │
│                                                                 │
│ Detección en Traccar:                                           │
│   IF (speed > speed_limit) THEN                                │
│      overspeeding_event = true                                 │
│      violation_magnitude = speed - speed_limit                 │
│      IF (violation > threshold) THEN alert_driver               │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ HÁBITO: "CONDUCCIÓN DEFENSIVA"                                 │
├────────────────────────────────────────────────────────────────┤
│ Indicadores:                                                    │
│ • Aceleración gradual (< 0.2 m/s²)                             │
│ • Frenadas anticipadas (ve rojo lejano, frena lento)           │
│ • Velocidad predecible (baja varianza)                         │
│ • Cumplimiento de límites (0% violaciones)                     │
│ • Espaciamiento entre vehículos (mantiene distancia)           │
│                                                                 │
│ Impacto:                                                        │
│ • -15% consumo de combustible                                  │
│ • -40% desgaste de frenos                                      │
│ • -70% riesgo de accidente                                     │
│ • Asegurador: -20% prima                                       │
│                                                                 │
│ Detección en Traccar:                                           │
│   defensive_score = 100                                        │
│   - COUNT(harsh_events) * weight                               │
│   - COUNT(overspeeding) * weight                               │
│   + continuity_bonus  # si es consistente                      │
└────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│ HÁBITO: "CONDUCCIÓN NOCTURNA"                                  │
├────────────────────────────────────────────────────────────────┤
│ Indicadores:                                                    │
│ • % de km entre 22:00-06:00                                    │
│ • Especialmente 02:00-05:00 (madrugada)                        │
│ • Patrón: ¿todos los días o solo ciertos?                     │
│ • Duración de viajes nocturnos                                 │
│                                                                 │
│ Impacto:                                                        │
│ • 2.8x mayor riesgo de fatiga                                  │
│ • 3.0x mayor riesgo de accidente                               │
│ • Visibilidad reducida = menor tiempo de reacción              │
│ • Asegurador: +30% prima para conducción nocturna              │
│                                                                 │
│ Detección en Traccar:                                           │
│   night_hours = COUNT(positions WHERE HOUR(device_time) >= 22)│
│   night_pct = night_hours / total_hours                        │
│   early_morning = COUNT(...WHERE HOUR BETWEEN 2 AND 5)         │
│   IF (night_pct > 20%) THEN risk_profile = high_fatigue        │
└────────────────────────────────────────────────────────────────┘
```

---

## 📊 MATRIZ: HÁBITOS → MONETIZACIÓN

```
┌─────────────────────────┬──────────────┬────────────┬──────────────┐
│ HÁBITO DETECTADO        │ SEÑAL EN DB  │ CASO DE    │ VALOR $      │
│                         │              │ NEGOCIO    │              │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Conducción Agresiva     │ harsh_*      │ Analytics  │ $10-20/mes   │
│ (Count high)            │ accel_events │ UBI        │ Premium ↑    │
│                         │              │            │ 25-30%       │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Cumplimiento Velocidad  │ overspeeding │ Analytics  │ Eficiencia   │
│ (Count low)             │ _pct         │ UBI        │ Premium ↓    │
│                         │              │            │ 15-20%       │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Horas Nocturnas         │ time_of_day  │ UBI        │ Premium ↑    │
│ (% high)                │ hour_bucket  │ Analytics  │ 20-35%       │
│                         │              │ (fatiga)   │              │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Consumo Anómalo         │ fuel_used    │ Analytics  │ Maintenance  │
│ (40% arriba promedio)   │ fuel_level   │ Predictivo │ Alert +      │
│                         │ anomaly_flag │            │ $50-100      │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Parones no Planificados │ stopped_time │ Analytics  │ Eficiencia   │
│ (Muchas pausas)         │ event_reason │ (KPI)      │ Mejora ops   │
│                         │              │            │              │
├─────────────────────────┼──────────────┼────────────┼──────────────┤
│ Consistencia Baja       │ std_dev_     │ UBI        │ Premium ↑    │
│ (Varianza alta)         │ speed, accel │ Predictivo │ 10-15%       │
│                         │ trend_change │            │ (riesgo)     │
└─────────────────────────┴──────────────┴────────────┴──────────────┘
```

---

## 🎭 PERFILES DE CONDUCTOR (EMERGEN DE HÁBITOS)

### Clustering de Hábitos

```python
# Machine Learning: K-Means sobre hábitos

from sklearn.cluster import KMeans
import numpy as np

# Variables por conductor (agregación de 30 días)
features = [
    harsh_acceleration_events,      # 0-100 eventos
    harsh_braking_events,           # 0-80 eventos
    overspeeding_pct,               # 0-100%
    night_driving_pct,              # 0-50%
    consistency_variance_speed,     # 0-20 km/h std
    fuel_efficiency_vs_expected,    # -40% a +20%
    idle_time_pct,                  # 0-60%
]

kmeans = KMeans(n_clusters=5, random_state=42)
driver_clusters = kmeans.fit_predict(features)

# Resultado: 5 perfiles de conductor
```

### Los 5 Perfiles Típicos

```
┌──────────────────────────────────────────────────────────────┐
│ PERFIL 1: "El Profesional" (~20% de conductores)            │
├──────────────────────────────────────────────────────────────┤
│ Características:                                              │
│ • Harsh events: 2-5 por mes                                  │
│ • Overspeeding: < 5%                                         │
│ • Night driving: < 2%                                        │
│ • Fuel efficiency: +10% vs promedio                          │
│ • Consistencia: ALTA                                         │
│                                                               │
│ Score UBI: 18/100 (SAFE)                                     │
│ Premium: -20%                                                │
│ Valor Monetizable:                                           │
│   • Vender como "Green Driver" a asegurador                 │
│   • Dashboard: Modelo de referencia (benchmarking)           │
│   • Certificación: "Safe Driver" (marketing)                │
│   • Revenue: $50-100/conductor/año                           │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ PERFIL 2: "El Pragmático" (~35% de conductores)             │
├──────────────────────────────────────────────────────────────┤
│ Características:                                              │
│ • Harsh events: 15-25 por mes                                │
│ • Overspeeding: 5-15%                                        │
│ • Night driving: 5-10%                                       │
│ • Fuel efficiency: -5% vs promedio                           │
│ • Consistencia: MEDIA                                        │
│                                                               │
│ Score UBI: 48/100 (MEDIUM)                                   │
│ Premium: Neutral (0%)                                        │
│ Valor Monetizable:                                           │
│   • Target para "gamification" (mejorar hábitos)            │
│   • Incentivos: "Baja 5 puntos = descuento $10"             │
│   • App de coaching: Recomendaciones semanales              │
│   • Revenue: $30-50/conductor/año                            │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ PERFIL 3: "El Apresurago" (~25% de conductores)             │
├──────────────────────────────────────────────────────────────┤
│ Características:                                              │
│ • Harsh events: 40-60 por mes                                │
│ • Overspeeding: 20-35%                                       │
│ • Night driving: 15-25%                                      │
│ • Fuel efficiency: -25% vs promedio                          │
│ • Consistencia: BAJA                                         │
│                                                               │
│ Score UBI: 72/100 (HIGH RISK)                                │
│ Premium: +40%                                                │
│ Valor Monetizable:                                           │
│   • Vender "High Risk" a asegurador especial                │
│   • Tracking intenso (reportes diarios vs mensuales)        │
│   • Interventions: GPS activado + alertas en tiempo real    │
│   • Revenue: $100-200/conductor/año                          │
│   • Alert Sistema: $50/mes adicional                         │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ PERFIL 4: "El Noctámbulo" (~12% de conductores)             │
├──────────────────────────────────────────────────────────────┤
│ Características:                                              │
│ • Harsh events: 30-50 por mes                                │
│ • Overspeeding: 40-60% (noche = menos control)               │
│ • Night driving: 60-80% (conducción mayoritaria)             │
│ • Fuel efficiency: Impredecible                              │
│ • Consistencia: VARÍA MUCHO (día vs noche = 2 personas)    │
│                                                               │
│ Score UBI: 85/100 (VERY HIGH RISK)                           │
│ Premium: +60-80%                                             │
│ Valor Monetizable:                                           │
│   • Vender a asegurador especializado en "night ops"        │
│   • Ofrecer rotación: "Pasa a turno diurno = -30% prima"   │
│   • Fatiga detection: Análisis de patrones de sueño         │
│   • Revenue: $200-300/conductor/año                          │
│   • Safety System: $100-150/mes                              │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ PERFIL 5: "El Riesgoso" (~8% de conductores)                │
├──────────────────────────────────────────────────────────────┤
│ Características:                                              │
│ • Harsh events: >80 por mes (¡EXTREMO!)                      │
│ • Overspeeding: 50-70%                                       │
│ • Night driving: 30-40%                                      │
│ • Fuel efficiency: -40% a -60%                               │
│ • Consistencia: MUY BAJA (impredecible)                      │
│ • Historial: Múltiples incidentes/accidentes                │
│                                                               │
│ Score UBI: 95/100 (UNINSURABLE en algunos mercados)         │
│ Premium: +100% o RECHAZADO                                   │
│ Valor Monetizable:                                           │
│   • Vender a asegurador especializado en "high risk"        │
│   • Opción: Capacitación obligatoria ($500-1000)            │
│   • Monitoreo 24/7: $200-300/mes                             │
│   • Revenue: $500-1000/conductor/año                         │
│   • PERO: Requiere intervención directa (baja escalabilidad) │
└──────────────────────────────────────────────────────────────┘
```

---

## 💡 IMPLICACIONES ÉTICAS & LEGALES DE HÁBITOS

### El Dilema de la Vigilancia

```
PROBLEMA: Saber que alguien conduce "agresivamente" = sabes mucho
de su personalidad, estrés, origen/destino, frecuencia de viajes

DATOS QUE EMERGEN SIN PREGUNTAR:
├─ ¿Dónde vive? (origen diario de viajes)
├─ ¿Dónde trabaja? (destino principal)
├─ ¿Está estresado? (rough driving = probable estrés)
├─ ¿Bebe/duerme mal? (night driving + harsh events)
├─ ¿Tiene hijos? (paradas frecuentes en escuelas)
├─ ¿Está enfermo? (cambios abruptos en patrón)
└─ ¿Está en relación? (viajes a casas de pareja)

REGULACIÓN REQUERIDA:
✓ GDPR: Consentimiento explícito para "profiling"
✓ CCPA: Derecho a saber qué se infiere sobre ti
✓ Local: Posibles leyes de privacidad de transporte
✓ Laboral: ¿Puede empresa usar para despedir conductor?
```

### Casos de Uso Legales vs Ilegales

```
✅ LEGAL (Consentimiento Informado)
├─ Empresa USA hábitos para entrenar conductores
├─ Asegurador USA datos para calcular prima justa
├─ Conductor OPT-IN a app para mejorar conducción
└─ Conductor ACEPTA compartir datos para obtener descuento

❌ ILEGAL (Sin Consentimiento / Discriminatorio)
├─ Vender a tercero "este driver vive en barrio X"
├─ Usar hábitos para discriminar en contratación
├─ Discriminar por raza/género (si se infiere de patrones)
├─ Vender a banco: "Conductor de riesgo = mal crédito"
└─ Usar para predecir enfermedades sin consentimiento

⚠️ GRIS (Requiere Legal Review)
├─ ¿Puede despedir conductor por score bajo?
├─ ¿Puede compartir datos con policía?
├─ ¿Puede usar para perfilado geográfico?
├─ ¿Puede usar en machine learning sin especificar uso?
└─ ¿Puede usar "hábitos históricos" después años?
```

---

## 📈 EJEMPLO REAL: Simulación de Variación de Hábitos

```
CONDUCTOR: Carlos
Período: Enero 2024 → Junio 2024

ENERO:
├─ Harsh events: 12/mes
├─ Overspeeding: 3%
├─ Night driving: 2%
├─ UBI Score: 22 (SAFE) → Premium -15%

FEBRERO (SIN CAMBIOS EXTERNOS):
├─ Harsh events: 14/mes
├─ Overspeeding: 4%
├─ Night driving: 3%
├─ UBI Score: 28 (SAFE) → Premium -10%
├─ Cambio: +25% harsh events
└─ Interpretación: Clima lluvioso (peores condiciones)

MARZO (CAMBIO PERSONAL):
├─ Harsh events: 35/mes ⚠️  (3x más)
├─ Overspeeding: 18% ⚠️   (6x más)
├─ Night driving: 12% ⚠️  (4x más)
├─ UBI Score: 65 (MEDIUM-HIGH RISK) → Premium +25%
├─ Cambio: Radical
└─ Interpretación: ¿Cambió de turno? ¿Problema personal? ¿Auto nuevo?

ABRIL:
├─ Harsh events: 38/mes
├─ Overspeeding: 20%
├─ Night driving: 14%
├─ UBI Score: 72 (HIGH RISK) → Premium +40%
└─ Interpretación: Hábito se consolidó (no es pico temporal)

MAYO (INTERVENCIÓN):
├─ Empresa instala app de coaching
├─ Carlos recibe feedback semanal
├─ Recompensa: "Baja a score 50 = $20 extra/semana"
├─ Harsh events: 28/mes (-26% mejora)
├─ Overspeeding: 12% (-40% mejora)
├─ Night driving: 14% (sin cambio; turno sigue igual)
├─ UBI Score: 52 (MEDIUM) → Premium +15%
└─ Interpretación: ¡Funciona la gamificación!

JUNIO:
├─ Harsh events: 18/mes (continúa mejorando)
├─ Overspeeding: 7%
├─ Night driving: 13%
├─ UBI Score: 38 (SAFE-MEDIUM) → Premium +5%
├─ Cambio: -47% respecto pico (Marzo)
└─ Conclusión: Carlos recuperó buen comportamiento
              → Economizó: 40% × 5 meses = $200 en premios

MONETIZACIÓN REALIZADA:
├─ Tracking premium: +$100/mes (mayo-junio)
├─ Coaching app: +$30/mes
├─ Improved data quality: +$20/mes (feedback loop)
└─ Total generado: $450 por 1 conductor en 6 meses
```

---

## 🎯 CONCLUSIÓN: VARIABLES EXPLOTABLES

### Ranking de Valor Monetizable por Variable

```
1. OVERSPEEDING (Velocidad)              │ $$$$$$ │ Asegurador + UBI
   └─ Más correlación con accidentes     │        │
   
2. HARSH ACCELERATION/BRAKING             │ $$$$$ │ Asegurador + Maintenance
   └─ Predice desgaste + riesgo          │        │
   
3. NIGHT DRIVING                          │ $$$$$ │ Asegurador + Fatigue
   └─ 3x riesgo; detecta violaciones     │        │
   
4. FUEL CONSUMPTION                       │ $$$$ │ Analytics + Maintenance
   └─ Directo a ROI del cliente          │        │
   
5. TRAFFIC PATTERNS (Agregado)            │ $$$$ │ Govt + Urban Planner
   └─ Anonimizado; vender a municipios   │        │
   
6. CONSISTENCY / VARIANCE                 │ $$$ │ Asegurador (predictibilidad)
   └─ Baja varianza = más confiable      │        │
   
7. IDLE TIME / EFFICIENCY                 │ $$ │ Analytics (KPI)
   └─ Operacional; bajo interés externo  │        │
   
8. GEOFENCE COMPLIANCE                    │ $$ │ Analytics + Logistics
   └─ Especializado; nicho               │        │
```

### Revenue por Variable (Estimado Anual)

```
Conductor Promedio:
├─ Overspeeding data sold      → $50-100/año
├─ UBI Premium adjustment       → $200-400/año (asegurador paga)
├─ Fuel analytics dashboard     → $30-50/año
├─ Predictive maintenance data  → $20-30/año
├─ Behavioral coaching app      → $40-80/año
└─ Aggregated traffic data      → $5-10/año (su contribución)

TOTAL por conductor: $345-670/año

Flota de 1000 conductores:
→ $345,000-670,000/año
→ Escenario base: $500,000/año (conservador)
```

