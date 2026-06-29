# Modelo de Hábitos Conductuales: Guía Técnica Completa

## PARTE 1: ARQUITECTURA GENERAL

---

## 🏗️ Arquitectura del Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. RECOLECCIÓN DE DATOS                                         │
├─────────────────────────────────────────────────────────────────┤
│ GPS Device (cada 1-5 segundos)                                  │
│    ↓ Traccar Server                                             │
│ Tablas: TC_POSITIONS, TC_EVENTS, TC_DEVICES                    │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 2. PREPARACIÓN Y LIMPIEZA                                       │
├─────────────────────────────────────────────────────────────────┤
│ • Validar datos (eliminar outliers)                             │
│ • Sincronizar timestamps                                         │
│ • Llenar gaps (datos faltantes)                                 │
│ • Normalizar unidades (km/h, m/s, etc)                         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 3. FEATURES ENGINEERING                                         │
├─────────────────────────────────────────────────────────────────┤
│ • Calcular velocidad, aceleración, frenado                      │
│ • Detectar eventos (harsh, overspeeding, etc)                   │
│ • Agregar por períodos (hora, día, semana)                      │
│ • Crear variables derivadas (varianza, percentiles)             │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 4. CLUSTERING & SEGMENTACIÓN                                    │
├─────────────────────────────────────────────────────────────────┤
│ • K-Means: Agrupar conductores similares                        │
│ • Gaussian Mixture Models: Probabilidades suaves                │
│ • Hierarchical Clustering: Dendrogramas                         │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 5. SCORING Y PERFILES                                           │
├─────────────────────────────────────────────────────────────────┤
│ • Score de riesgo (0-100)                                        │
│ • Asignar perfil (Profesional, Pragmático, etc)                │
│ • Calcular percentiles (vs resto de población)                  │
└─────────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────────┐
│ 6. ALMACENAMIENTO & API                                         │
├─────────────────────────────────────────────────────────────────┤
│ • Guardar en TC_DRIVER_SAFETY_SCORE                             │
│ • Exponer vía API REST                                          │
│ • Actualizar diariamente (ETL)                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## PARTE 2: EXTRACCIÓN DE DATOS (SQL)

---

## 🔍 Paso 1: Extraer Posiciones y Eventos

```sql
-- QUERY 1: Obtener posiciones con detalles de dispositivo
SELECT 
    p.id,
    p.device_id,
    d.name as device_name,
    d.unique_id,
    p.server_time,
    p.device_time,
    p.latitude,
    p.longitude,
    p.altitude,
    p.speed,          -- Velocidad instantánea (km/h)
    p.course,         -- Dirección (0-360 grados)
    p.accuracy,       -- Precisión GPS (metros)
    p.address,
    -- Atributos JSON del vehículo
    p.attributes->>'acceleration' as accel_raw,
    p.attributes->>'g_sensor' as g_sensor_raw
FROM tc_positions p
JOIN tc_devices d ON p.device_id = d.id
WHERE 
    p.device_time >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
    AND p.device_time <= CURDATE()
    AND p.valid = TRUE
ORDER BY p.device_id, p.device_time;
```

```sql
-- QUERY 2: Obtener eventos (harsh driving, speeding, etc)
SELECT 
    e.id,
    e.device_id,
    e.type,           -- 'deviceOverspeed', 'harsh_acceleration', etc
    e.event_time,
    e.position_id,
    -- Información del evento
    CASE 
        WHEN e.type = 'deviceOverspeed' THEN 1
        WHEN e.type LIKE '%harsh%' THEN 1
        WHEN e.type = 'deviceMoving' THEN 0
        WHEN e.type = 'deviceStopped' THEN 0
        ELSE 0
    END as is_negative_event,
    -- Magnitud del evento (si está disponible)
    e.attributes->>'magnitude' as magnitude,
    e.attributes->>'speed' as event_speed,
    e.attributes->>'acceleration' as event_accel
FROM tc_events e
WHERE 
    e.event_time >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
    AND e.event_time <= CURDATE()
ORDER BY e.device_id, e.event_time;
```

---

## PARTE 3: FEATURE ENGINEERING (Python/Pandas)

---

## ⚙️ Paso 2: Crear Variables de Hábito

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
import psycopg2  # PostgreSQL driver

class BehaviorFeatureExtractor:
    """Extrae features de hábitos conductuales de datos GPS"""
    
    def __init__(self, db_connection):
        self.conn = db_connection
        
    def load_positions(self, device_id, days=30):
        """Cargar posiciones de dispositivo para últimos N días"""
        query = f"""
        SELECT 
            id, device_id, server_time, device_time,
            latitude, longitude, speed, accuracy
        FROM tc_positions
        WHERE device_id = {device_id}
            AND device_time >= NOW() - INTERVAL '{days} days'
            AND valid = TRUE
        ORDER BY device_time ASC
        """
        df = pd.read_sql(query, self.conn)
        df['device_time'] = pd.to_datetime(df['device_time'])
        return df
    
    def load_events(self, device_id, days=30):
        """Cargar eventos de dispositivo"""
        query = f"""
        SELECT 
            id, device_id, type, event_time,
            attributes->'magnitude' as magnitude
        FROM tc_events
        WHERE device_id = {device_id}
            AND event_time >= NOW() - INTERVAL '{days} days'
        ORDER BY event_time ASC
        """
        df = pd.read_sql(query, self.conn)
        df['event_time'] = pd.to_datetime(df['event_time'])
        return df
    
    def calculate_acceleration(self, positions_df):
        """
        Calcular aceleración a partir de cambio de velocidad
        Fórmula: a = (v2 - v1) / Δt
        """
        positions_df = positions_df.sort_values('device_time')
        
        # Cambio en velocidad (km/h) → convertir a m/s
        positions_df['delta_speed'] = positions_df['speed'].diff()
        
        # Cambio en tiempo (segundos)
        positions_df['delta_time'] = \
            positions_df['device_time'].diff().dt.total_seconds()
        
        # Aceleración en m/s²
        # 1 km/h = 0.2777 m/s, entonces (Δ km/h) * 0.2777 / Δsec = m/s²
        positions_df['acceleration_m_s2'] = \
            (positions_df['delta_speed'] * 0.2777) / \
            positions_df['delta_time'].clip(lower=0.1)  # Evitar división por 0
        
        # Clasificar como "harsh" si |aceleración| > 0.4 m/s²
        positions_df['is_harsh_accel'] = \
            positions_df['acceleration_m_s2'].abs() > 0.4
        
        return positions_df
    
    def calculate_overspeeding(self, positions_df):
        """
        Detectar exceso de velocidad
        Requiere tabla de límites por ubicación (lat/lon)
        """
        # SIMPLIFICADO: Asumir límite genérico por tipo de zona
        # En implementación real, usar geofence o tabla de límites
        
        positions_df['speed_limit'] = 60  # Defecto (zona urbana)
        
        # Sobrecarga: si velocidad > límite
        positions_df['is_overspeeding'] = \
            positions_df['speed'] > positions_df['speed_limit']
        
        positions_df['overspeed_magnitude'] = \
            positions_df['speed'] - positions_df['speed_limit']
        
        return positions_df
    
    def extract_hourly_features(self, positions_df, events_df):
        """
        Agregar datos por hora (rolling window)
        Esto normaliza variaciones intra-día
        """
        positions_df['hour'] = positions_df['device_time'].dt.floor('H')
        
        hourly_agg = positions_df.groupby('hour').agg({
            'speed': ['mean', 'max', 'min', 'std'],
            'acceleration_m_s2': ['mean', 'std'],
            'is_harsh_accel': 'sum',      # Contar eventos
            'is_overspeeding': 'sum',
            'accuracy': 'mean'
        }).reset_index()
        
        # Renombrar columnas
        hourly_agg.columns = [
            'hour', 'speed_mean', 'speed_max', 'speed_min', 'speed_std',
            'accel_mean', 'accel_std', 'harsh_events', 'overspeeding_events',
            'accuracy_mean'
        ]
        
        return hourly_agg
    
    def extract_daily_features(self, positions_df, events_df):
        """
        Crear features diarios (el "corazón" del modelo)
        Estos son los inputs para clustering
        """
        positions_df['date'] = positions_df['device_time'].dt.date
        
        # Filtrar solo viajes (cuando speed > 0)
        driving_df = positions_df[positions_df['speed'] > 0].copy()
        
        daily_features = pd.DataFrame()
        
        for date in positions_df['date'].unique():
            day_data = positions_df[positions_df['date'] == date]
            day_driving = driving_df[driving_df['date'] == date]
            day_events = events_df[events_df['event_time'].dt.date == date]
            
            # === VARIABLES DE VELOCIDAD ===
            avg_speed = day_driving['speed'].mean()
            max_speed = day_driving['speed'].max()
            speed_std = day_driving['speed'].std()
            
            # === VARIABLES DE ACELERACIÓN ===
            harsh_accel_count = day_data['is_harsh_accel'].sum()
            accel_std = day_data['acceleration_m_s2'].std()
            
            # === VARIABLES DE CUMPLIMIENTO ===
            overspeeding_count = day_data['is_overspeeding'].sum()
            total_samples = len(day_data[day_data['speed'] > 0])
            overspeeding_pct = (overspeeding_count / total_samples * 100) \
                if total_samples > 0 else 0
            
            # === VARIABLES TEMPORALES ===
            night_hours = len(day_data[
                day_data['device_time'].dt.hour.isin(range(22, 24)) |
                day_data['device_time'].dt.hour.isin(range(0, 6))
            ])
            night_pct = night_hours / len(day_data) * 100 if len(day_data) > 0 else 0
            
            early_morning = len(day_data[
                day_data['device_time'].dt.hour.isin(range(2, 5))
            ])
            
            # === VARIABLES DE EFICIENCIA ===
            total_distance_km = day_driving['speed'].sum() * 0.001  # Aproximado
            active_hours = len(day_driving['device_time'].dt.floor('H').unique())
            
            # === VARIABLES DE EVENTOS ===
            negative_events = len(day_events[
                day_events['type'].isin([
                    'deviceOverspeed', 'harsh_acceleration', 
                    'harsh_braking', 'deviceUnknown'
                ])
            ])
            
            daily_features = pd.concat([daily_features, pd.DataFrame({
                'date': [date],
                'avg_speed': [avg_speed],
                'max_speed': [max_speed],
                'speed_std': [speed_std if not np.isnan(speed_std) else 0],
                'harsh_accel_count': [harsh_accel_count],
                'accel_std': [accel_std if not np.isnan(accel_std) else 0],
                'overspeeding_count': [overspeeding_count],
                'overspeeding_pct': [overspeeding_pct],
                'night_pct': [night_pct],
                'early_morning_count': [early_morning],
                'total_distance_km': [total_distance_km],
                'active_hours': [active_hours],
                'negative_events': [negative_events]
            })], ignore_index=True)
        
        return daily_features
    
    def aggregate_monthly_features(self, daily_features):
        """
        Agregar features diarios a nivel mensual
        Este es el nivel final usado para scoring y clustering
        """
        monthly = {
            # Velocidad
            'avg_speed_month': daily_features['avg_speed'].mean(),
            'max_speed_month': daily_features['max_speed'].max(),
            'speed_consistency': 1 - (daily_features['speed_std'].mean() / 
                                      daily_features['avg_speed'].mean()) \
                                 if daily_features['avg_speed'].mean() > 0 else 0,
            
            # Aceleración (hábito agresivo)
            'harsh_accel_per_day': daily_features['harsh_accel_count'].mean(),
            'accel_variability': daily_features['accel_std'].mean(),
            
            # Cumplimiento de límites
            'overspeeding_incidents_total': daily_features['overspeeding_count'].sum(),
            'overspeeding_pct_avg': daily_features['overspeeding_pct'].mean(),
            
            # Fatiga (conducción nocturna)
            'night_driving_pct': daily_features['night_pct'].mean(),
            'early_morning_count': daily_features['early_morning_count'].sum(),
            
            # Eficiencia
            'total_distance_km': daily_features['total_distance_km'].sum(),
            'avg_active_hours': daily_features['active_hours'].mean(),
            
            # Eventos negativos
            'total_negative_events': daily_features['negative_events'].sum(),
            'events_per_day': daily_features['negative_events'].mean()
        }
        
        return monthly

# === EJEMPLO DE USO ===
if __name__ == "__main__":
    # Conectar a BD
    import psycopg2
    conn = psycopg2.connect(
        host="localhost",
        database="traccar",
        user="traccar",
        password="***"
    )
    
    extractor = BehaviorFeatureExtractor(conn)
    
    # Procesar dispositivo
    device_id = 123
    positions = extractor.load_positions(device_id)
    events = extractor.load_events(device_id)
    
    # Features
    positions = extractor.calculate_acceleration(positions)
    positions = extractor.calculate_overspeeding(positions)
    
    hourly = extractor.extract_hourly_features(positions, events)
    daily = extractor.extract_daily_features(positions, events)
    monthly = extractor.aggregate_monthly_features(daily)
    
    print("Features mensuales extraídos:")
    for key, value in monthly.items():
        print(f"  {key}: {value:.2f}")
```

---

## PARTE 4: CLUSTERING Y SEGMENTACIÓN

---

## 🎯 Paso 3: Agrupar Conductores en Perfiles

```python
from sklearn.preprocessing import StandardScaler
from sklearn.cluster import KMeans
from sklearn.mixture import GaussianMixture
import matplotlib.pyplot as plt

class ConductorProfiler:
    """Segmenta conductores en perfiles basado en hábitos"""
    
    def __init__(self, n_clusters=5):
        self.n_clusters = n_clusters
        self.scaler = StandardScaler()
        self.kmeans = KMeans(n_clusters=n_clusters, random_state=42)
        self.profile_names = None
    
    def prepare_data(self, conductor_features_list):
        """
        Input: Lista de dicts con features de cada conductor
        Output: Array normalizado para clustering
        
        conductor_features_list = [
            {
                'conductor_id': 1,
                'avg_speed': 45,
                'harsh_accel_per_day': 12,
                'overspeeding_pct': 5,
                'night_pct': 10,
                ...
            },
            ...
        ]
        """
        df = pd.DataFrame(conductor_features_list)
        
        # Features a usar (normalizadas)
        feature_cols = [
            'avg_speed_month',
            'harsh_accel_per_day',
            'overspeeding_pct_avg',
            'night_driving_pct',
            'speed_consistency'
        ]
        
        X = df[feature_cols].fillna(0).values
        X_scaled = self.scaler.fit_transform(X)
        
        return df, X_scaled
    
    def cluster(self, conductor_features_list):
        """Ejecutar K-Means clustering"""
        df, X_scaled = self.prepare_data(conductor_features_list)
        
        # Fit clustering
        clusters = self.kmeans.fit_predict(X_scaled)
        df['cluster'] = clusters
        
        # Analizar cada cluster
        self.analyze_clusters(df)
        
        return df, clusters
    
    def analyze_clusters(self, df):
        """Analizar características de cada cluster"""
        print("\n=== ANÁLISIS DE CLUSTERS ===\n")
        
        cluster_names = []
        
        for cluster_id in range(self.n_clusters):
            cluster_data = df[df['cluster'] == cluster_id]
            
            print(f"CLUSTER {cluster_id} ({len(cluster_data)} conductores)")
            print("-" * 50)
            
            # Características promedio
            avg_speed = cluster_data['avg_speed_month'].mean()
            harsh_accel = cluster_data['harsh_accel_per_day'].mean()
            overspeeding = cluster_data['overspeeding_pct_avg'].mean()
            night = cluster_data['night_driving_pct'].mean()
            consistency = cluster_data['speed_consistency'].mean()
            
            print(f"  Velocidad promedio: {avg_speed:.1f} km/h")
            print(f"  Eventos de aceleración/día: {harsh_accel:.1f}")
            print(f"  Exceso de velocidad: {overspeeding:.1f}%")
            print(f"  Conducción nocturna: {night:.1f}%")
            print(f"  Consistencia: {consistency:.2f}")
            
            # Asignar nombre basado en características
            if harsh_accel < 5 and overspeeding < 5 and consistency > 0.8:
                name = "PROFESIONAL"
            elif harsh_accel < 20 and overspeeding < 20 and night < 15:
                name = "PRAGMÁTICO"
            elif harsh_accel > 40 or overspeeding > 30:
                name = "APRESURAGO"
            elif night > 40:
                name = "NOCTÁMBULO"
            else:
                name = "RIESGOSO"
            
            cluster_names.append(name)
            print(f"  PERFIL: {name}")
            print()
        
        self.profile_names = cluster_names
        return cluster_names

# === EJEMPLO DE USO ===
if __name__ == "__main__":
    # Simular datos de 100 conductores
    np.random.seed(42)
    
    conductors_data = []
    for i in range(100):
        # Generar perfiles variados
        profile_type = np.random.choice(['safe', 'normal', 'aggressive', 'night'], p=[0.2, 0.4, 0.25, 0.15])
        
        if profile_type == 'safe':
            data = {
                'conductor_id': i,
                'avg_speed_month': np.random.normal(45, 5),
                'harsh_accel_per_day': np.random.normal(2, 1),
                'overspeeding_pct_avg': np.random.normal(2, 1),
                'night_driving_pct': np.random.normal(3, 2),
                'speed_consistency': np.random.normal(0.9, 0.05)
            }
        elif profile_type == 'normal':
            data = {
                'conductor_id': i,
                'avg_speed_month': np.random.normal(50, 8),
                'harsh_accel_per_day': np.random.normal(15, 5),
                'overspeeding_pct_avg': np.random.normal(12, 8),
                'night_driving_pct': np.random.normal(10, 5),
                'speed_consistency': np.random.normal(0.7, 0.1)
            }
        elif profile_type == 'aggressive':
            data = {
                'conductor_id': i,
                'avg_speed_month': np.random.normal(65, 10),
                'harsh_accel_per_day': np.random.normal(50, 15),
                'overspeeding_pct_avg': np.random.normal(35, 15),
                'night_driving_pct': np.random.normal(15, 8),
                'speed_consistency': np.random.normal(0.4, 0.1)
            }
        else:  # night
            data = {
                'conductor_id': i,
                'avg_speed_month': np.random.normal(60, 10),
                'harsh_accel_per_day': np.random.normal(45, 20),
                'overspeeding_pct_avg': np.random.normal(40, 20),
                'night_driving_pct': np.random.normal(60, 15),
                'speed_consistency': np.random.normal(0.35, 0.15)
            }
        
        conductors_data.append(data)
    
    # Clustering
    profiler = ConductorProfiler(n_clusters=5)
    df_clustered, clusters = profiler.cluster(conductors_data)
    
    print("\nDistribución de clusters:")
    print(df_clustered['cluster'].value_counts().sort_index())
```

---

## PARTE 5: SCORING Y SCORING FORMULA

---

## 📊 Paso 4: Calcular Score UBI (0-100)

```python
class UBIScoreCalculator:
    """Calcula score de riesgo UBI basado en hábitos"""
    
    @staticmethod
    def calculate_speed_score(overspeeding_pct, max_speed, speed_limit=60):
        """
        Score de velocidad (0-35 puntos)
        Mide cumplimiento de límites de velocidad
        """
        # Penalización por % de tiempo sobre límite
        speed_penalty = min(overspeeding_pct / 3, 25)  # Máx 25 puntos
        
        # Penalización por velocidad máxima
        if max_speed > speed_limit + 40:
            max_speed_penalty = 10
        elif max_speed > speed_limit + 20:
            max_speed_penalty = 5
        else:
            max_speed_penalty = 0
        
        speed_score = speed_penalty + max_speed_penalty
        return min(speed_score, 35)
    
    @staticmethod
    def calculate_acceleration_score(harsh_accel_per_day, accel_std):
        """
        Score de aceleración (0-25 puntos)
        Mide agresividad en aceleración y frenado
        """
        # Contar eventos harsh
        accel_penalty = min(harsh_accel_per_day * 2, 20)  # Máx 20 puntos
        
        # Variabilidad (si es muy variable = erático)
        if accel_std > 1.0:
            variability_penalty = 5
        else:
            variability_penalty = 0
        
        accel_score = accel_penalty + variability_penalty
        return min(accel_score, 25)
    
    @staticmethod
    def calculate_time_score(night_driving_pct, early_morning_count):
        """
        Score temporal (0-20 puntos)
        Penaliza conducción en horarios de riesgo (noche/madrugada)
        """
        # Conducción nocturna general
        night_penalty = min(night_driving_pct / 2, 10)  # Máx 10 puntos
        
        # Madrugada especialmente peligrosa
        early_morning_penalty = min(early_morning_count * 2, 10)  # Máx 10 puntos
        
        time_score = night_penalty + early_morning_penalty
        return min(time_score, 20)
    
    @staticmethod
    def calculate_consistency_score(speed_consistency, harsh_accel_std):
        """
        Score de consistencia (0-15 puntos)
        Evalúa predictibilidad (baja varianza = más seguro)
        """
        consistency_penalty = 0
        
        # Si consistency < 0.5, es muy variable (impredecible)
        if speed_consistency < 0.5:
            consistency_penalty += 10
        elif speed_consistency < 0.7:
            consistency_penalty += 5
        
        # Aceleración muy variable = erático
        if harsh_accel_std > 1.5:
            consistency_penalty += 5
        
        return min(consistency_penalty, 15)
    
    def calculate_overall_score(self, features_dict):
        """
        FÓRMULA FINAL DE SCORE UBI
        
        Score = Σ (score_component × weight)
        Range: 0-100 (0=seguro, 100=muy riesgoso)
        """
        
        # Extraer features
        overspeeding_pct = features_dict.get('overspeeding_pct_avg', 0)
        max_speed = features_dict.get('max_speed_month', 50)
        harsh_accel = features_dict.get('harsh_accel_per_day', 0)
        accel_std = features_dict.get('accel_variability', 0)
        night_pct = features_dict.get('night_driving_pct', 0)
        early_morning = features_dict.get('early_morning_count', 0)
        consistency = features_dict.get('speed_consistency', 0.5)
        accel_variability = features_dict.get('accel_std', 0)
        
        # Calcular scores componentes
        speed_score = self.calculate_speed_score(
            overspeeding_pct, max_speed
        )
        accel_score = self.calculate_acceleration_score(
            harsh_accel, accel_std
        )
        time_score = self.calculate_time_score(
            night_pct, early_morning
        )
        consistency_score = self.calculate_consistency_score(
            consistency, accel_variability
        )
        
        # Pesos (suman 1.0)
        weights = {
            'speed': 0.45,          # 45% = velocidad es el mayor predictor
            'acceleration': 0.25,   # 25% = aceleración/frenado
            'time': 0.20,           # 20% = conducción nocturna
            'consistency': 0.10     # 10% = predictibilidad
        }
        
        # SCORE FINAL PONDERADO
        overall_score = (
            speed_score * weights['speed'] +
            accel_score * weights['acceleration'] +
            time_score * weights['time'] +
            consistency_score * weights['consistency']
        )
        
        # Redondear a 0-100
        overall_score = min(max(overall_score, 0), 100)
        
        # Clasificación de riesgo
        if overall_score < 30:
            risk_level = "SAFE"
        elif overall_score < 50:
            risk_level = "LOW-MEDIUM"
        elif overall_score < 70:
            risk_level = "MEDIUM-HIGH"
        else:
            risk_level = "HIGH"
        
        return {
            'overall_score': round(overall_score, 1),
            'speed_component': round(speed_score, 1),
            'acceleration_component': round(accel_score, 1),
            'time_component': round(time_score, 1),
            'consistency_component': round(consistency_score, 1),
            'risk_level': risk_level,
            'premium_adjustment': self.score_to_premium_adjustment(overall_score)
        }
    
    @staticmethod
    def score_to_premium_adjustment(score):
        """
        Convertir score a ajuste de prima de seguro
        0-30: -20% (descuento)
        30-50: 0% (neutral)
        50-70: +20% a +50%
        70-100: +50% a +200%
        """
        if score < 30:
            adjustment = -0.20
        elif score < 50:
            adjustment = (score - 30) / 20 * (-0.20)  # Gradual hacia 0
        elif score < 70:
            adjustment = (score - 50) / 20 * 0.50      # Gradual 0 a +50%
        else:
            adjustment = 0.50 + (score - 70) / 30 * 1.50  # +50% a +200%
        
        return {
            'multiplier': round(1 + adjustment, 2),
            'adjustment_pct': round(adjustment * 100, 1),
            'interpretation': f"Prima base × {round(1 + adjustment, 2)}"
        }

# === EJEMPLO DE USO ===
if __name__ == "__main__":
    calculator = UBIScoreCalculator()
    
    # Perfil de conductor "Apresurago"
    features_aggressive = {
        'overspeeding_pct_avg': 25,
        'max_speed_month': 95,
        'harsh_accel_per_day': 35,
        'accel_variability': 0.8,
        'night_driving_pct': 18,
        'early_morning_count': 6,
        'speed_consistency': 0.35,
        'accel_std': 1.2
    }
    
    result = calculator.calculate_overall_score(features_aggressive)
    
    print("\n=== SCORE UBI ===")
    print(f"Score Overall: {result['overall_score']}/100")
    print(f"Nivel de Riesgo: {result['risk_level']}")
    print(f"Ajuste de Prima: {result['premium_adjustment']['interpretation']}")
    print(f"\nBreakdown:")
    print(f"  Velocidad: {result['speed_component']}/35")
    print(f"  Aceleración: {result['acceleration_component']}/25")
    print(f"  Tiempo: {result['time_component']}/20")
    print(f"  Consistencia: {result['consistency_component']}/15")
```

---

## PARTE 6: IMPLEMENTACIÓN EN BASE DE DATOS

---

## 💾 Paso 5: Guardar Scores Calculados

```sql
-- Crear tabla de scores (si no existe)
CREATE TABLE IF NOT EXISTS tc_driver_safety_score (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    device_id INT NOT NULL,
    score_date DATE NOT NULL,
    
    -- Score general
    overall_score INT,                      -- 0-100
    risk_level VARCHAR(20),                 -- SAFE, LOW, MEDIUM, HIGH
    
    -- Componentes
    speed_component DECIMAL(5,2),
    acceleration_component DECIMAL(5,2),
    time_component DECIMAL(5,2),
    consistency_component DECIMAL(5,2),
    
    -- Contadores
    total_trips INT,
    overspeeding_incidents INT,
    harsh_accelerations INT,
    harsh_brakings INT,
    total_distance_km DECIMAL(10,2),
    
    -- Comparativa
    percentile_in_fleet INT,                -- 0-100 (donde está vs otros)
    trend_vs_last_week DECIMAL(5,2),       -- % cambio
    
    -- Premium
    premium_multiplier DECIMAL(4,2),
    premium_adjustment_pct DECIMAL(5,2),
    
    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    UNIQUE KEY `device_date` (device_id, score_date),
    FOREIGN KEY (device_id) REFERENCES tc_devices(id),
    INDEX idx_score_date (score_date),
    INDEX idx_risk_level (risk_level)
);

-- === STORED PROCEDURE para calcular scores diarios ===

DELIMITER $$

CREATE PROCEDURE update_daily_safety_scores()
BEGIN
    DECLARE device_id_var INT;
    DECLARE done INT DEFAULT FALSE;
    
    DECLARE device_cursor CURSOR FOR 
        SELECT DISTINCT device_id FROM tc_devices WHERE disabled = FALSE;
    
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = TRUE;
    
    OPEN device_cursor;
    
    read_loop: LOOP
        FETCH device_cursor INTO device_id_var;
        IF done THEN
            LEAVE read_loop;
        END IF;
        
        -- Insertar score diario para dispositivo
        INSERT INTO tc_driver_safety_score (
            device_id,
            score_date,
            overall_score,
            risk_level,
            speed_component,
            acceleration_component,
            time_component,
            consistency_component,
            total_trips,
            overspeeding_incidents,
            harsh_accelerations,
            total_distance_km,
            premium_multiplier
        )
        SELECT
            device_id_var,
            CURDATE(),
            ROUND(
                (
                    COALESCE(speed_comp, 0) * 0.45 +
                    COALESCE(accel_comp, 0) * 0.25 +
                    COALESCE(time_comp, 0) * 0.20 +
                    COALESCE(consistency_comp, 0) * 0.10
                ), 1
            ) as overall_score,
            CASE
                WHEN overall_score < 30 THEN 'SAFE'
                WHEN overall_score < 50 THEN 'LOW-MEDIUM'
                WHEN overall_score < 70 THEN 'MEDIUM-HIGH'
                ELSE 'HIGH'
            END,
            COALESCE(speed_comp, 0),
            COALESCE(accel_comp, 0),
            COALESCE(time_comp, 0),
            COALESCE(consistency_comp, 0),
            COUNT(DISTINCT e.id) as total_trips,
            SUM(CASE WHEN e.type = 'deviceOverspeed' THEN 1 ELSE 0 END),
            SUM(CASE WHEN e.type LIKE '%harsh%' THEN 1 ELSE 0 END),
            SUM(p.speed) * 0.001 / 3600,  -- Aproximación
            ROUND(1 + (overall_score - 50) / 50 * 0.50, 2)  -- Ajuste prima
        FROM (
            -- Subquery: Calcular componentes
            SELECT
                CASE WHEN overspeeding_pct > 30 THEN 35
                     WHEN overspeeding_pct > 15 THEN 25
                     WHEN overspeeding_pct > 5 THEN 15
                     ELSE 5
                END as speed_comp,
                CASE WHEN harsh_count > 50 THEN 25
                     WHEN harsh_count > 25 THEN 15
                     WHEN harsh_count > 10 THEN 8
                     ELSE 3
                END as accel_comp,
                CASE WHEN night_pct > 40 THEN 20
                     WHEN night_pct > 20 THEN 12
                     ELSE 5
                END as time_comp,
                CASE WHEN consistency < 0.4 THEN 15
                     WHEN consistency < 0.6 THEN 10
                     ELSE 3
                END as consistency_comp
            FROM (
                SELECT
                    device_id_var as device_id,
                    SUM(CASE WHEN p.speed > 60 THEN 1 ELSE 0 END) / COUNT(*) * 100 
                        as overspeeding_pct,
                    SUM(CASE WHEN e.type LIKE '%harsh%' THEN 1 ELSE 0 END) 
                        as harsh_count,
                    SUM(CASE WHEN HOUR(p.device_time) >= 22 
                                OR HOUR(p.device_time) < 6 THEN 1 ELSE 0 END) 
                        / COUNT(*) * 100 as night_pct,
                    1 - (STDDEV(p.speed) / AVG(p.speed)) as consistency
                FROM tc_positions p
                LEFT JOIN tc_events e ON p.device_id = e.device_id 
                    AND DATE(p.device_time) = DATE(e.event_time)
                WHERE p.device_id = device_id_var
                    AND DATE(p.device_time) = CURDATE()
                    AND p.valid = TRUE
            ) t
        ) components
        LEFT JOIN tc_events e ON e.device_id = device_id_var
        LEFT JOIN tc_positions p ON p.device_id = device_id_var
        WHERE DATE(e.event_time) = CURDATE()
            AND DATE(p.device_time) = CURDATE()
        ON DUPLICATE KEY UPDATE
            overall_score = VALUES(overall_score),
            risk_level = VALUES(risk_level),
            updated_at = CURRENT_TIMESTAMP;
    
    END LOOP;
    CLOSE device_cursor;
END $$

DELIMITER ;

-- Ejecutar cada noche a las 2 AM
-- CREATE EVENT daily_score_update
-- ON SCHEDULE EVERY 1 DAY
-- STARTS '2024-07-01 02:00:00'
-- DO CALL update_daily_safety_scores();
```

---

## PARTE 7: API PARA EXPONER SCORES

---

## 🔌 Paso 6: API REST para Acceder a Scores

```python
from flask import Flask, jsonify, request
from datetime import datetime, timedelta
import psycopg2
import psycopg2.extras

app = Flask(__name__)

# Conexión a BD
def get_db_connection():
    return psycopg2.connect(
        host="localhost",
        database="traccar",
        user="traccar",
        password="***"
    )

@app.route('/api/v1/driver/<int:device_id>/score/latest', methods=['GET'])
def get_latest_score(device_id):
    """
    GET /api/v1/driver/123/score/latest
    
    Obtener score más reciente de un conductor
    """
    conn = get_db_connection()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    query = """
    SELECT 
        device_id,
        score_date,
        overall_score,
        risk_level,
        speed_component,
        acceleration_component,
        time_component,
        consistency_component,
        premium_multiplier,
        percentile_in_fleet
    FROM tc_driver_safety_score
    WHERE device_id = %s
    ORDER BY score_date DESC
    LIMIT 1
    """
    
    cur.execute(query, (device_id,))
    result = cur.fetchone()
    
    if result:
        return jsonify({
            'success': True,
            'data': dict(result)
        })
    else:
        return jsonify({
            'success': False,
            'error': 'No score found for device'
        }), 404

@app.route('/api/v1/driver/<int:device_id>/score/history', methods=['GET'])
def get_score_history(device_id):
    """
    GET /api/v1/driver/123/score/history?days=30
    
    Historial de scores (últimos N días)
    """
    days = request.args.get('days', 30, type=int)
    
    conn = get_db_connection()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    query = """
    SELECT 
        score_date,
        overall_score,
        risk_level,
        premium_multiplier
    FROM tc_driver_safety_score
    WHERE device_id = %s
        AND score_date >= NOW() - INTERVAL %s DAY
    ORDER BY score_date ASC
    """
    
    cur.execute(query, (device_id, days))
    results = cur.fetchall()
    
    # Calcular trend
    if len(results) > 1:
        first_score = results[0]['overall_score']
        last_score = results[-1]['overall_score']
        trend = ((last_score - first_score) / first_score * 100) if first_score > 0 else 0
    else:
        trend = 0
    
    return jsonify({
        'success': True,
        'device_id': device_id,
        'period_days': days,
        'trend_pct': round(trend, 2),
        'data': [dict(row) for row in results]
    })

@app.route('/api/v1/fleet/<int:fleet_id>/drivers/ranking', methods=['GET'])
def get_fleet_ranking(fleet_id):
    """
    GET /api/v1/fleet/1/drivers/ranking
    
    Ranking de conductores en flota
    """
    conn = get_db_connection()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    query = """
    SELECT 
        d.id as device_id,
        d.name,
        dss.overall_score,
        dss.risk_level,
        dss.score_date,
        ROW_NUMBER() OVER (ORDER BY dss.overall_score ASC) as rank
    FROM tc_driver_safety_score dss
    JOIN tc_devices d ON dss.device_id = d.id
    WHERE d.group_id = %s
        AND dss.score_date = CURDATE()
    ORDER BY dss.overall_score ASC
    """
    
    cur.execute(query, (fleet_id,))
    results = cur.fetchall()
    
    return jsonify({
        'success': True,
        'fleet_id': fleet_id,
        'date': str(datetime.now().date()),
        'total_drivers': len(results),
        'ranking': [dict(row) for row in results]
    })

@app.route('/api/v1/driver/<int:device_id>/interventions/suggested', methods=['GET'])
def get_interventions(device_id):
    """
    GET /api/v1/driver/123/interventions/suggested
    
    Sugerir intervenciones basadas en score
    """
    conn = get_db_connection()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    # Obtener score actual
    cur.execute("""
    SELECT overall_score, speed_component, acceleration_component, 
           time_component, consistency_component
    FROM tc_driver_safety_score
    WHERE device_id = %s
    ORDER BY score_date DESC
    LIMIT 1
    """, (device_id,))
    
    score_data = cur.fetchone()
    
    if not score_data:
        return jsonify({'error': 'No score found'}), 404
    
    interventions = []
    
    # Generar recomendaciones basadas en score
    if score_data['speed_component'] > 20:
        interventions.append({
            'category': 'speed_compliance',
            'priority': 'HIGH',
            'message': 'Alto exceso de velocidad detectado. Considere sesión de entrenamiento.',
            'suggested_action': 'speed_training_module'
        })
    
    if score_data['acceleration_component'] > 15:
        interventions.append({
            'category': 'harsh_driving',
            'priority': 'MEDIUM',
            'message': 'Aceleración/frenado brusco. Recuerde mantener conducción suave.',
            'suggested_action': 'defensive_driving_tips'
        })
    
    if score_data['time_component'] > 10:
        interventions.append({
            'category': 'fatigue_risk',
            'priority': 'MEDIUM',
            'message': 'Conducción nocturna frecuente. Asegúrese de descanso adecuado.',
            'suggested_action': 'fatigue_assessment'
        })
    
    if score_data['consistency_component'] > 10:
        interventions.append({
            'category': 'inconsistency',
            'priority': 'LOW',
            'message': 'Estilo de conducción variable. Mantenga mayor consistencia.',
            'suggested_action': 'consistency_monitoring'
        })
    
    return jsonify({
        'success': True,
        'device_id': device_id,
        'current_score': score_data['overall_score'],
        'suggested_interventions': interventions
    })

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

---

## PARTE 8: MONITOREO Y ACTUALIZACION

---

## 📈 Paso 7: Pipeline Diario (ETL)

```python
from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.triggers.cron import CronTrigger
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class DailyBehaviorModelUpdate:
    """Ejecuta actualización diaria del modelo de hábitos"""
    
    def __init__(self, db_connection):
        self.conn = db_connection
        self.extractor = BehaviorFeatureExtractor(db_connection)
        self.profiler = ConductorProfiler(n_clusters=5)
        self.calculator = UBIScoreCalculator()
    
    def run_daily_update(self):
        """Ejecución principal (llamada cada noche)"""
        logger.info("=== Iniciando actualización diaria de modelo ===")
        
        try:
            # 1. Obtener todos los dispositivos activos
            cur = self.conn.cursor()
            cur.execute("""
            SELECT id FROM tc_devices 
            WHERE disabled = FALSE 
            ORDER BY id
            """)
            device_ids = [row[0] for row in cur.fetchall()]
            
            logger.info(f"Procesando {len(device_ids)} dispositivos")
            
            # 2. Procesar cada dispositivo
            all_features = []
            
            for device_id in device_ids:
                try:
                    # Extraer datos
                    positions = self.extractor.load_positions(device_id, days=30)
                    events = self.extractor.load_events(device_id, days=30)
                    
                    if len(positions) < 10:
                        logger.debug(f"Dispositivo {device_id}: datos insuficientes")
                        continue
                    
                    # Feature engineering
                    positions = self.extractor.calculate_acceleration(positions)
                    positions = self.extractor.calculate_overspeeding(positions)
                    
                    daily_features = self.extractor.extract_daily_features(
                        positions, events
                    )
                    monthly_features = \
                        self.extractor.aggregate_monthly_features(daily_features)
                    
                    # Calcular score
                    monthly_features['device_id'] = device_id
                    score_result = self.calculator.calculate_overall_score(
                        monthly_features
                    )
                    
                    # Guardar en DB
                    self._save_score_to_db(device_id, score_result)
                    
                    all_features.append(monthly_features)
                    logger.debug(f"✓ Dispositivo {device_id}: Score {score_result['overall_score']}/100")
                
                except Exception as e:
                    logger.error(f"Error procesando dispositivo {device_id}: {str(e)}")
                    continue
            
            # 3. Calcular percentiles (comparativa)
            self._update_percentiles(device_ids)
            
            # 4. Detectar cambios significativos
            self._alert_on_score_changes(device_ids)
            
            logger.info("=== Actualización completada ===")
            return True
        
        except Exception as e:
            logger.error(f"Error en actualización diaria: {str(e)}")
            return False
    
    def _save_score_to_db(self, device_id, score_result):
        """Guardar score calculado en BD"""
        cur = self.conn.cursor()
        
        query = """
        INSERT INTO tc_driver_safety_score (
            device_id, score_date, overall_score, risk_level,
            speed_component, acceleration_component, time_component,
            consistency_component, premium_multiplier, premium_adjustment_pct
        ) VALUES (%s, CURDATE(), %s, %s, %s, %s, %s, %s, %s, %s)
        ON DUPLICATE KEY UPDATE
            overall_score = VALUES(overall_score),
            risk_level = VALUES(risk_level),
            speed_component = VALUES(speed_component),
            acceleration_component = VALUES(acceleration_component),
            time_component = VALUES(time_component),
            consistency_component = VALUES(consistency_component),
            premium_multiplier = VALUES(premium_multiplier),
            premium_adjustment_pct = VALUES(premium_adjustment_pct),
            updated_at = CURRENT_TIMESTAMP
        """
        
        cur.execute(query, (
            device_id,
            score_result['overall_score'],
            score_result['risk_level'],
            score_result['speed_component'],
            score_result['acceleration_component'],
            score_result['time_component'],
            score_result['consistency_component'],
            score_result['premium_adjustment']['multiplier'],
            score_result['premium_adjustment']['adjustment_pct']
        ))
        
        self.conn.commit()
    
    def _update_percentiles(self, device_ids):
        """Calcular percentil de cada conductor vs flota"""
        cur = self.conn.cursor()
        
        for device_id in device_ids:
            query = """
            UPDATE tc_driver_safety_score dss
            SET percentile_in_fleet = (
                SELECT ROUND(
                    (COUNT(*) * 100.0 / (SELECT COUNT(*) FROM tc_driver_safety_score WHERE score_date = CURDATE()))
                )
                FROM tc_driver_safety_score t
                WHERE t.score_date = CURDATE()
                    AND t.overall_score <= dss.overall_score
            )
            WHERE dss.device_id = %s AND dss.score_date = CURDATE()
            """
            
            cur.execute(query, (device_id,))
        
        self.conn.commit()
    
    def _alert_on_score_changes(self, device_ids):
        """Alertar si hay cambios significativos en score"""
        cur = self.conn.cursor()
        
        for device_id in device_ids:
            cur.execute("""
            SELECT 
                today.overall_score,
                yesterday.overall_score,
                (today.overall_score - yesterday.overall_score) as change
            FROM tc_driver_safety_score today
            LEFT JOIN tc_driver_safety_score yesterday 
                ON today.device_id = yesterday.device_id
                AND yesterday.score_date = DATE_SUB(today.score_date, INTERVAL 1 DAY)
            WHERE today.device_id = %s 
                AND today.score_date = CURDATE()
            """, (device_id,))
            
            result = cur.fetchone()
            if result:
                today_score, yesterday_score, change = result
                
                # Si cambio > 20 puntos, alertar
                if yesterday_score and abs(change) > 20:
                    direction = "MEJORÓ" if change < 0 else "EMPEORÓ"
                    logger.warning(
                        f"ALERTA: Dispositivo {device_id} {direction} "
                        f"{abs(change):.0f} puntos ({yesterday_score} → {today_score})"
                    )

# === CONFIGURAR SCHEDULER ===
def start_scheduler(db_connection):
    """Inicia el scheduler para ejecutar actualización diaria"""
    scheduler = BackgroundScheduler()
    
    updater = DailyBehaviorModelUpdate(db_connection)
    
    # Ejecutar cada día a las 2 AM
    scheduler.add_job(
        updater.run_daily_update,
        trigger=CronTrigger(hour=2, minute=0),
        name='daily_behavior_model_update',
        misfire_grace_time=300
    )
    
    scheduler.start()
    logger.info("✓ Scheduler iniciado: modelo se actualiza diariamente a las 2:00 AM")
    
    return scheduler
```

---

## RESUMEN: FLUJO COMPLETO

```
DÍA 1-30: RECOLECCIÓN
├─ GPS data: 1M+ posiciones por dispositivo
└─ Eventos: acelerar, frenar, velocidad, etc

DÍA 31: PROCESAMIENTO
├─ Extraer features (velocidad, aceleración, horarios)
├─ Normalizar y limpiar datos
├─ Crear variables derivadas
└─ Agregar a nivel mensual

DÍA 31: CLUSTERING
├─ K-Means: Agrupar 5 perfiles
├─ Analizar características de cada cluster
└─ Asignar nombre a perfil

DÍA 31: SCORING
├─ Calcular componentes (velocidad, aceleración, tiempo, consistencia)
├─ Ponderar: 45% + 25% + 20% + 10% = Score final
├─ Convertir a prima de seguros
└─ Guardar en BD

DÍA 31+: MONITOREO
├─ Calcular percentiles
├─ Detectar cambios significativos
├─ Alertar si cambia >20 puntos
└─ Exponer via API

CADA MES: RECALCULAR
└─ Repetir ciclo completo con datos más recientes
```

---

## CASOS DE USO FINALES

### Para Analytics:
```
GET /api/v1/driver/123/score/latest
→ Mostrar en dashboard actual score, componentes, ranking
```

### Para Seguros:
```
GET /api/v1/driver/123/score/history?days=30
→ Validar estabilidad, calcular prima
```

### Para Coaching:
```
GET /api/v1/driver/123/interventions/suggested
→ Dar feedback personalizado, sugerir mejoras
```

### Para Managers:
```
GET /api/v1/fleet/1/drivers/ranking
→ Identificar conductores riesgosos, planificar entrenamientos
```

---

**¡Con este modelo tienes hábitos conductuales cuantificables, scorificables y monetizables!** ✅
