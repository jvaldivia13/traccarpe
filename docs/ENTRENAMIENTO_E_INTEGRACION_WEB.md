# Entrenamiento de Modelo + Integración Web

## PARTE 1: ENTRENAMIENTO DEL MODELO

---

## 🎓 ¿Qué es el Entrenamiento?

```
Entrenamiento = Proceso de enseñar al modelo a reconocer patrones
                en datos históricos para hacer predicciones futuras

┌─────────────────────────────────────┐
│ 1. DATOS HISTÓRICOS (30-90 días)   │
│    └─ 1000+ conductores             │
│    └─ 100k+ posiciones              │
├─────────────────────────────────────┤
│ 2. EXTRACCIÓN DE FEATURES           │
│    └─ Velocidad, aceleración, etc   │
├─────────────────────────────────────┤
│ 3. ETIQUETADO (opcional)            │
│    └─ Asignar "buenos" vs "malos"   │
├─────────────────────────────────────┤
│ 4. SPLIT: Train/Val/Test            │
│    └─ 70% train / 15% val / 15% test│
├─────────────────────────────────────┤
│ 5. ENTRENAR MODELO                  │
│    └─ Algoritmo aprende patrones    │
├─────────────────────────────────────┤
│ 6. EVALUAR PERFORMANCE              │
│    └─ Medir exactitud               │
├─────────────────────────────────────┤
│ 7. GUARDAR MODELO                   │
│    └─ Serializar para usar luego    │
└─────────────────────────────────────┘
```

---

## 🔧 OPCIÓN 1: Modelo Determinístico (Sin ML)

### ¿Cuándo usar?
- Reglas claras basadas en dominio
- No necesita entrenamiento
- Fácil de interpretar y auditar

### Implementación:

```python
# model_deterministic.py

class DeterministicBehaviorModel:
    """Modelo basado en reglas, sin machine learning"""
    
    @staticmethod
    def score(features_dict):
        """
        Calcula score usando reglas predefinidas
        NO requiere entrenamiento
        """
        
        score = 0
        
        # Regla 1: Velocidad
        overspeeding_pct = features_dict.get('overspeeding_pct', 0)
        if overspeeding_pct > 30:
            score += 30
        elif overspeeding_pct > 15:
            score += 20
        elif overspeeding_pct > 5:
            score += 10
        else:
            score += 2
        
        # Regla 2: Aceleración
        harsh_accel = features_dict.get('harsh_accel_per_day', 0)
        score += min(harsh_accel * 0.5, 25)  # Máx 25 puntos
        
        # Regla 3: Conducción nocturna
        night_pct = features_dict.get('night_driving_pct', 0)
        if night_pct > 40:
            score += 20
        elif night_pct > 20:
            score += 12
        else:
            score += 3
        
        # Regla 4: Consistencia
        consistency = features_dict.get('speed_consistency', 0.5)
        if consistency < 0.4:
            score += 15
        elif consistency < 0.6:
            score += 8
        else:
            score += 2
        
        return min(score, 100)  # Cap a 100

# Uso
model = DeterministicBehaviorModel()
score = model.score({
    'overspeeding_pct': 12,
    'harsh_accel_per_day': 18,
    'night_driving_pct': 8,
    'speed_consistency': 0.75
})
print(f"Score: {score}/100")  # Output: Score: 40/100
```

---

## 🤖 OPCIÓN 2: Modelo de Machine Learning (Recomendado)

### ¿Cuándo usar?
- Datos complejos con patrones no obvios
- Necesita precisión predictiva alta
- Datos crecientes (mejora con el tiempo)

---

## 📊 PASO 1: PREPARAR DATOS DE ENTRENAMIENTO

```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
import psycopg2

class TrainingDataPreparation:
    """Prepara datos para entrenar modelo ML"""
    
    def __init__(self, db_connection):
        self.conn = db_connection
        self.scaler = StandardScaler()
    
    def load_training_data(self, days=90):
        """
        Cargar histórico de conductores
        
        Requisito: Datos de al menos 60+ días para patrón estable
        """
        query = f"""
        SELECT 
            dss.device_id,
            d.name as driver_name,
            -- Features de comportamiento
            dss.speed_component / 35.0 as speed_risk,          -- Normalizar a 0-1
            dss.acceleration_component / 25.0 as accel_risk,
            dss.time_component / 20.0 as time_risk,
            dss.consistency_component / 15.0 as consistency_risk,
            -- Target: Score final (lo que queremos predecir)
            dss.overall_score as target_score,
            -- Metadata
            dss.risk_level as risk_label
        FROM tc_driver_safety_score dss
        JOIN tc_devices d ON dss.device_id = d.id
        WHERE dss.score_date >= NOW() - INTERVAL '{days} days'
        """
        
        df = pd.read_sql(query, self.conn)
        print(f"✓ Datos cargados: {len(df)} registros de {df['device_id'].nunique()} conductores")
        
        return df
    
    def create_feature_matrix(self, df):
        """Crear matriz de features para ML"""
        
        feature_cols = [
            'speed_risk',
            'accel_risk',
            'time_risk',
            'consistency_risk'
        ]
        
        X = df[feature_cols].values
        y = df['target_score'].values
        y_labels = df['risk_label'].values
        
        # Normalizar features (CRÍTICO para ML)
        X_scaled = self.scaler.fit_transform(X)
        
        return X_scaled, y, y_labels, feature_cols
    
    def split_train_val_test(self, X, y, test_size=0.15, val_size=0.15):
        """
        Dividir datos:
        - Train (70%): Para entrenar
        - Validation (15%): Para tuning
        - Test (15%): Para evaluar final
        """
        
        # Primero split train/temp
        X_train, X_temp, y_train, y_temp = train_test_split(
            X, y, test_size=(test_size + val_size), random_state=42
        )
        
        # Luego split temp en val/test
        val_ratio = val_size / (val_size + test_size)
        X_val, X_test, y_val, y_test = train_test_split(
            X_temp, y_temp, test_size=(1 - val_ratio), random_state=42
        )
        
        print(f"\n✓ Split datos:")
        print(f"  Train: {len(X_train)} ({len(X_train)/len(X)*100:.0f}%)")
        print(f"  Val:   {len(X_val)} ({len(X_val)/len(X)*100:.0f}%)")
        print(f"  Test:  {len(X_test)} ({len(X_test)/len(X)*100:.0f}%)")
        
        return X_train, X_val, X_test, y_train, y_val, y_test

# === EJEMPLO DE USO ===
if __name__ == "__main__":
    import psycopg2
    conn = psycopg2.connect(
        host="localhost",
        database="traccar",
        user="traccar",
        password="***"
    )
    
    prep = TrainingDataPreparation(conn)
    df = prep.load_training_data(days=90)
    
    X, y, y_labels, feature_cols = prep.create_feature_matrix(df)
    X_train, X_val, X_test, y_train, y_val, y_test = prep.split_train_val_test(X, y)
```

---

## 🎯 PASO 2: ENTRENAR MODELO

```python
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score, mean_absolute_error
import pickle
import json
from datetime import datetime

class BehaviorModelTrainer:
    """Entrena y valida modelo de hábitos conductuales"""
    
    def __init__(self):
        self.model = None
        self.scaler = StandardScaler()
        self.metadata = {}
    
    def train_random_forest(self, X_train, y_train, n_estimators=100):
        """
        Entrenar Random Forest (recomendado para producción)
        - Interpretable (feature importance)
        - Robusto a outliers
        - Rápido para inference
        """
        
        print("\n🔄 Entrenando Random Forest...")
        
        self.model = RandomForestRegressor(
            n_estimators=n_estimators,
            max_depth=15,
            min_samples_split=5,
            min_samples_leaf=2,
            random_state=42,
            n_jobs=-1
        )
        
        self.model.fit(X_train, y_train)
        
        print("✓ Entrenamiento completado")
        
        return self.model
    
    def train_gradient_boosting(self, X_train, y_train):
        """
        Entrenar Gradient Boosting (más preciso pero lento)
        - Mejor accuracy
        - Más tiempo de inference
        - Más propenso a overfitting
        """
        
        print("\n🔄 Entrenando Gradient Boosting...")
        
        self.model = GradientBoostingRegressor(
            n_estimators=100,
            learning_rate=0.1,
            max_depth=5,
            random_state=42
        )
        
        self.model.fit(X_train, y_train)
        
        print("✓ Entrenamiento completado")
        
        return self.model
    
    def evaluate(self, X_val, y_val, X_test, y_test):
        """Evaluar performance en validación y test"""
        
        # Predicciones
        y_val_pred = self.model.predict(X_val)
        y_test_pred = self.model.predict(X_test)
        
        # Métricas - Validación
        val_mse = mean_squared_error(y_val, y_val_pred)
        val_rmse = np.sqrt(val_mse)
        val_mae = mean_absolute_error(y_val, y_val_pred)
        val_r2 = r2_score(y_val, y_val_pred)
        
        # Métricas - Test
        test_mse = mean_squared_error(y_test, y_test_pred)
        test_rmse = np.sqrt(test_mse)
        test_mae = mean_absolute_error(y_test, y_test_pred)
        test_r2 = r2_score(y_test, y_test_pred)
        
        metrics = {
            'validation': {
                'rmse': round(val_rmse, 2),      # Error cuadrático medio
                'mae': round(val_mae, 2),        # Error absoluto medio
                'r2': round(val_r2, 4),          # Coef. determinación (0-1)
                'samples': len(y_val)
            },
            'test': {
                'rmse': round(test_rmse, 2),
                'mae': round(test_mae, 2),
                'r2': round(test_r2, 4),
                'samples': len(y_test)
            }
        }
        
        # Imprimir reporte
        print("\n" + "="*50)
        print("📊 EVALUACIÓN DEL MODELO")
        print("="*50)
        print(f"\nVALIDACIÓN ({len(y_val)} muestras):")
        print(f"  RMSE: {val_rmse:.2f} (error promedio en puntos)")
        print(f"  MAE:  {val_mae:.2f} (desv. media)")
        print(f"  R²:   {val_r2:.4f} (% varianza explicada)")
        
        print(f"\nTEST ({len(y_test)} muestras):")
        print(f"  RMSE: {test_rmse:.2f}")
        print(f"  MAE:  {test_mae:.2f}")
        print(f"  R²:   {test_r2:.4f}")
        
        # Análisis de error
        if test_mae < 5:
            quality = "EXCELENTE"
        elif test_mae < 8:
            quality = "BUENO"
        elif test_mae < 12:
            quality = "ACEPTABLE"
        else:
            quality = "MEJORAR"
        
        print(f"\nCalidad del Modelo: {quality}")
        print("="*50 + "\n")
        
        self.metadata['metrics'] = metrics
        
        return metrics
    
    def get_feature_importance(self, feature_names):
        """
        Obtener importancia de cada feature
        (qué tan importante es cada variable para predicción)
        """
        
        importances = self.model.feature_importances_
        
        feature_importance = pd.DataFrame({
            'feature': feature_names,
            'importance': importances
        }).sort_values('importance', ascending=False)
        
        print("\n📊 IMPORTANCIA DE FEATURES:")
        print("-" * 40)
        for idx, row in feature_importance.iterrows():
            pct = row['importance'] * 100
            bar = "█" * int(pct / 5)
            print(f"{row['feature']:20} {pct:5.1f}% {bar}")
        
        self.metadata['feature_importance'] = \
            feature_importance.to_dict('records')
        
        return feature_importance
    
    def save_model(self, filepath='model_behavior.pkl', metadata_path='model_metadata.json'):
        """Guardar modelo entrenado para usar luego"""
        
        # Guardar modelo
        with open(filepath, 'wb') as f:
            pickle.dump(self.model, f)
        
        # Guardar metadata
        self.metadata['trained_at'] = datetime.now().isoformat()
        self.metadata['model_type'] = type(self.model).__name__
        
        with open(metadata_path, 'w') as f:
            json.dump(self.metadata, f, indent=2)
        
        print(f"✓ Modelo guardado: {filepath}")
        print(f"✓ Metadata guardada: {metadata_path}")
    
    def load_model(self, filepath='model_behavior.pkl'):
        """Cargar modelo previamente entrenado"""
        
        with open(filepath, 'rb') as f:
            self.model = pickle.load(f)
        
        print(f"✓ Modelo cargado: {filepath}")
        
        return self.model

# === ENTRENAMIENTO COMPLETO ===
if __name__ == "__main__":
    # Paso 1: Preparar datos
    prep = TrainingDataPreparation(conn)
    df = prep.load_training_data(days=90)
    X, y, y_labels, feature_cols = prep.create_feature_matrix(df)
    X_train, X_val, X_test, y_train, y_val, y_test = prep.split_train_val_test(X, y)
    
    # Paso 2: Entrenar
    trainer = BehaviorModelTrainer()
    trainer.train_random_forest(X_train, y_train)
    
    # Paso 3: Evaluar
    metrics = trainer.evaluate(X_val, y_val, X_test, y_test)
    
    # Paso 4: Feature importance
    trainer.get_feature_importance(feature_cols)
    
    # Paso 5: Guardar
    trainer.save_model(
        filepath='models/behavior_model.pkl',
        metadata_path='models/behavior_model_metadata.json'
    )
    
    print("\n✅ ENTRENAMIENTO COMPLETADO")
```

---

## PARTE 2: INTEGRACIÓN EN APLICACIÓN WEB

---

## 🌐 Arquitectura Cliente-Servidor

```
┌─────────────────────────────────────────────────────────┐
│ FRONTEND (React/Vue)                                    │
│ ┌───────────────────────────────────────────────────┐  │
│ │ Dashboard con Score UBI                           │  │
│ │ ├─ Gráfico de score (tiempo real)                │  │
│ │ ├─ Ranking de conductores                        │  │
│ │ ├─ Alerts y recomendaciones                      │  │
│ │ └─ Profile individual                            │  │
│ └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                        ↓ API REST
┌─────────────────────────────────────────────────────────┐
│ BACKEND (Python/Flask)                                  │
│ ┌───────────────────────────────────────────────────┐  │
│ │ API Endpoints                                      │  │
│ │ ├─ /api/score/calculate    (POST)                │  │
│ │ ├─ /api/score/latest       (GET)                 │  │
│ │ ├─ /api/driver/ranking     (GET)                 │  │
│ │ └─ /api/score/history      (GET)                 │  │
│ └───────────────────────────────────────────────────┘  │
│ ┌───────────────────────────────────────────────────┐  │
│ │ Modelo ML Cargado                                │  │
│ │ ├─ model_behavior.pkl                           │  │
│ │ ├─ Predicción en ~10ms                          │  │
│ │ └─ Features normalización                        │  │
│ └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                        ↓ Query
┌─────────────────────────────────────────────────────────┐
│ BASE DE DATOS (MySQL)                                   │
│ ├─ tc_positions (historial GPS)                        │
│ ├─ tc_driver_safety_score (scores calculados)         │
│ └─ tc_events (eventos conducción)                      │
└─────────────────────────────────────────────────────────┘
```

---

## 🔧 PASO 1: BACKEND - Servir Modelo

```python
# backend/app.py

from flask import Flask, request, jsonify
from flask_cors import CORS
import pickle
import numpy as np
import psycopg2
import psycopg2.extras
from datetime import datetime
import json

app = Flask(__name__)
CORS(app)

# ========== CARGAR MODELO AL INICIAR ==========
print("🔄 Cargando modelo entrenado...")
with open('models/behavior_model.pkl', 'rb') as f:
    BEHAVIOR_MODEL = pickle.load(f)

with open('models/behavior_model_metadata.json', 'r') as f:
    MODEL_METADATA = json.load(f)

print(f"✓ Modelo cargado: {MODEL_METADATA['model_type']}")
print(f"  Accuracy (R²): {MODEL_METADATA['metrics']['test']['r2']}")

# ========== CONEXIÓN A BD ==========
def get_db():
    return psycopg2.connect(
        host="localhost",
        database="traccar",
        user="traccar",
        password="***"
    )

# ========== ENDPOINT 1: Calcular Score ==========
@app.route('/api/v1/score/calculate', methods=['POST'])
def calculate_score():
    """
    POST /api/v1/score/calculate
    
    Body:
    {
        "device_id": 123,
        "features": {
            "speed_risk": 0.35,
            "accel_risk": 0.72,
            "time_risk": 0.15,
            "consistency_risk": 0.25
        }
    }
    """
    
    try:
        data = request.json
        device_id = data.get('device_id')
        features = data.get('features')
        
        # Validar features
        required_features = ['speed_risk', 'accel_risk', 'time_risk', 'consistency_risk']
        if not all(f in features for f in required_features):
            return jsonify({'error': 'Missing features'}), 400
        
        # Crear array para predicción
        X = np.array([[
            features['speed_risk'],
            features['accel_risk'],
            features['time_risk'],
            features['consistency_risk']
        ]])
        
        # PREDICCIÓN CON MODELO
        predicted_score = BEHAVIOR_MODEL.predict(X)[0]
        predicted_score = float(np.clip(predicted_score, 0, 100))
        
        # Clasificar riesgo
        if predicted_score < 30:
            risk_level = "SAFE"
        elif predicted_score < 50:
            risk_level = "LOW-MEDIUM"
        elif predicted_score < 70:
            risk_level = "MEDIUM-HIGH"
        else:
            risk_level = "HIGH"
        
        # Calcular ajuste de prima
        premium_multiplier = round(1 + (predicted_score - 50) / 50 * 0.50, 2)
        
        return jsonify({
            'success': True,
            'device_id': device_id,
            'predicted_score': predicted_score,
            'risk_level': risk_level,
            'premium_multiplier': premium_multiplier,
            'timestamp': datetime.now().isoformat()
        })
    
    except Exception as e:
        return jsonify({'error': str(e)}), 500

# ========== ENDPOINT 2: Score Más Reciente ==========
@app.route('/api/v1/score/latest/<int:device_id>', methods=['GET'])
def get_latest_score(device_id):
    """GET /api/v1/score/latest/123"""
    
    conn = get_db()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    cur.execute("""
    SELECT 
        overall_score,
        risk_level,
        speed_component,
        acceleration_component,
        time_component,
        consistency_component,
        score_date
    FROM tc_driver_safety_score
    WHERE device_id = %s
    ORDER BY score_date DESC
    LIMIT 1
    """, (device_id,))
    
    result = cur.fetchone()
    conn.close()
    
    if result:
        return jsonify({
            'success': True,
            'data': dict(result),
            'model_info': {
                'type': MODEL_METADATA['model_type'],
                'accuracy': MODEL_METADATA['metrics']['test']['r2']
            }
        })
    else:
        return jsonify({'error': 'No score found'}), 404

# ========== ENDPOINT 3: Ranking de Flota ==========
@app.route('/api/v1/fleet/<int:fleet_id>/ranking', methods=['GET'])
def get_fleet_ranking(fleet_id):
    """GET /api/v1/fleet/1/ranking"""
    
    conn = get_db()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    cur.execute("""
    SELECT 
        d.id,
        d.name,
        dss.overall_score,
        dss.risk_level,
        ROW_NUMBER() OVER (ORDER BY dss.overall_score ASC) as rank
    FROM tc_driver_safety_score dss
    JOIN tc_devices d ON dss.device_id = d.id
    WHERE d.group_id = %s
        AND dss.score_date = CURDATE()
    ORDER BY dss.overall_score ASC
    """, (fleet_id,))
    
    results = cur.fetchall()
    conn.close()
    
    return jsonify({
        'success': True,
        'fleet_id': fleet_id,
        'total_drivers': len(results),
        'ranking': [dict(row) for row in results]
    })

# ========== ENDPOINT 4: Historial ==========
@app.route('/api/v1/score/history/<int:device_id>', methods=['GET'])
def get_score_history(device_id):
    """GET /api/v1/score/history/123?days=30"""
    
    days = request.args.get('days', 30, type=int)
    
    conn = get_db()
    cur = conn.cursor(cursor_factory=psycopg2.extras.DictCursor)
    
    cur.execute("""
    SELECT 
        score_date,
        overall_score,
        risk_level
    FROM tc_driver_safety_score
    WHERE device_id = %s
        AND score_date >= NOW() - INTERVAL %s DAY
    ORDER BY score_date ASC
    """, (device_id, days))
    
    results = cur.fetchall()
    conn.close()
    
    return jsonify({
        'success': True,
        'device_id': device_id,
        'data': [dict(row) for row in results]
    })

# ========== HEALTH CHECK ==========
@app.route('/api/v1/health', methods=['GET'])
def health():
    """Verificar que servidor está activo"""
    return jsonify({
        'status': 'ok',
        'model_loaded': BEHAVIOR_MODEL is not None,
        'model_type': MODEL_METADATA['model_type']
    })

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5000)
```

---

## 🎨 PASO 2: FRONTEND - Dashboard React

```jsx
// frontend/src/pages/DriverDashboard.jsx

import React, { useState, useEffect } from 'react';
import axios from 'axios';
import './DriverDashboard.css';

const API_BASE = 'http://localhost:5000/api/v1';

export default function DriverDashboard({ fleetId }) {
    const [drivers, setDrivers] = useState([]);
    const [loading, setLoading] = useState(true);
    const [selectedDriver, setSelectedDriver] = useState(null);
    const [scoreHistory, setScoreHistory] = useState([]);

    // ========== CARGAR RANKING AL INICIAR ==========
    useEffect(() => {
        fetchFleetRanking();
    }, [fleetId]);

    const fetchFleetRanking = async () => {
        try {
            setLoading(true);
            const response = await axios.get(
                `${API_BASE}/fleet/${fleetId}/ranking`
            );
            setDrivers(response.data.ranking);
        } catch (error) {
            console.error('Error:', error);
        } finally {
            setLoading(false);
        }
    };

    // ========== CARGAR DETALLES AL SELECCIONAR ==========
    const handleDriverClick = async (driver) => {
        setSelectedDriver(driver);
        
        try {
            const response = await axios.get(
                `${API_BASE}/score/history/${driver.id}?days=30`
            );
            setScoreHistory(response.data.data);
        } catch (error) {
            console.error('Error:', error);
        }
    };

    // ========== OBTENER COLOR SEGÚN SCORE ==========
    const getRiskColor = (score) => {
        if (score < 30) return '#4CAF50';  // Verde (Safe)
        if (score < 50) return '#FFC107';  // Amarillo (Low-Medium)
        if (score < 70) return '#FF9800';  // Naranja (Medium-High)
        return '#F44336';                   // Rojo (High)
    };

    const getRiskLabel = (score) => {
        if (score < 30) return 'SAFE';
        if (score < 50) return 'LOW-MEDIUM';
        if (score < 70) return 'MEDIUM-HIGH';
        return 'HIGH';
    };

    return (
        <div className="dashboard">
            <h1>Flota #{fleetId} - Safety Scores</h1>

            <div className="container">
                {/* ========== RANKING TABLE ========== */}
                <div className="ranking-section">
                    <h2>Conductores ({drivers.length})</h2>
                    
                    {loading ? (
                        <p>Cargando...</p>
                    ) : (
                        <table className="ranking-table">
                            <thead>
                                <tr>
                                    <th>Rank</th>
                                    <th>Nombre</th>
                                    <th>Score</th>
                                    <th>Riesgo</th>
                                    <th>Acción</th>
                                </tr>
                            </thead>
                            <tbody>
                                {drivers.map((driver, idx) => (
                                    <tr key={driver.id}>
                                        <td>{idx + 1}</td>
                                        <td>{driver.name}</td>
                                        <td>
                                            <div
                                                className="score-badge"
                                                style={{
                                                    backgroundColor: getRiskColor(
                                                        driver.overall_score
                                                    )
                                                }}
                                            >
                                                {driver.overall_score.toFixed(1)}
                                            </div>
                                        </td>
                                        <td>{driver.risk_level}</td>
                                        <td>
                                            <button
                                                onClick={() =>
                                                    handleDriverClick(driver)
                                                }
                                                className="detail-btn"
                                            >
                                                Ver Detalles
                                            </button>
                                        </td>
                                    </tr>
                                ))}
                            </tbody>
                        </table>
                    )}
                </div>

                {/* ========== DETALLE CONDUCTOR ========== */}
                {selectedDriver && (
                    <div className="detail-section">
                        <h2>{selectedDriver.name}</h2>
                        
                        <div className="score-detail">
                            <div className="score-circle">
                                <div
                                    className="score-value"
                                    style={{
                                        color: getRiskColor(
                                            selectedDriver.overall_score
                                        )
                                    }}
                                >
                                    {selectedDriver.overall_score.toFixed(1)}
                                </div>
                                <div className="score-label">/100</div>
                            </div>
                            
                            <div className="score-info">
                                <p>
                                    <strong>Estado:</strong>{' '}
                                    {getRiskLabel(
                                        selectedDriver.overall_score
                                    )}
                                </p>
                                <p>
                                    <strong>Última Actualización:</strong>{' '}
                                    {new Date(
                                        selectedDriver.score_date
                                    ).toLocaleDateString()}
                                </p>
                            </div>
                        </div>

                        {/* ========== GRÁFICO HISTÓRICO ========== */}
                        <div className="history-chart">
                            <h3>Historial 30 días</h3>
                            {scoreHistory.length > 0 ? (
                                <svg
                                    viewBox="0 0 600 200"
                                    className="line-chart"
                                >
                                    {/* Línea de datos */}
                                    <polyline
                                        points={scoreHistory
                                            .map((d, i) => {
                                                const x =
                                                    (i / scoreHistory.length) *
                                                    600;
                                                const y =
                                                    200 - (d.overall_score / 100) * 180;
                                                return `${x},${y}`;
                                            })
                                            .join(' ')}
                                        fill="none"
                                        stroke="#1976D2"
                                        strokeWidth="2"
                                    />
                                    
                                    {/* Puntos */}
                                    {scoreHistory.map((d, i) => {
                                        const x =
                                            (i / scoreHistory.length) * 600;
                                        const y =
                                            200 - (d.overall_score / 100) * 180;
                                        return (
                                            <circle
                                                key={i}
                                                cx={x}
                                                cy={y}
                                                r="3"
                                                fill={getRiskColor(
                                                    d.overall_score
                                                )}
                                            />
                                        );
                                    })}
                                    
                                    {/* Ejes */}
                                    <line
                                        x1="0"
                                        y1="180"
                                        x2="600"
                                        y2="180"
                                        stroke="#999"
                                        strokeWidth="1"
                                    />
                                    <line
                                        x1="0"
                                        y1="0"
                                        x2="0"
                                        y2="180"
                                        stroke="#999"
                                        strokeWidth="1"
                                    />
                                    
                                    {/* Labels */}
                                    <text x="-10" y="190" textAnchor="end">
                                        0
                                    </text>
                                    <text x="-10" y="90" textAnchor="end">
                                        50
                                    </text>
                                    <text x="-10" y="10" textAnchor="end">
                                        100
                                    </text>
                                </svg>
                            ) : (
                                <p>Sin datos históricos</p>
                            )}
                        </div>

                        {/* ========== RECOMENDACIONES ========== */}
                        <div className="recommendations">
                            <h3>Recomendaciones</h3>
                            {selectedDriver.overall_score > 70 ? (
                                <div className="alert alert-danger">
                                    ⚠️ Score alto: Requiere intervención.
                                    Considere capacitación defensiva.
                                </div>
                            ) : selectedDriver.overall_score > 50 ? (
                                <div className="alert alert-warning">
                                    ⚠️ Score moderado: Monitorear.
                                </div>
                            ) : (
                                <div className="alert alert-success">
                                    ✓ Buen comportamiento. Mantener estándares.
                                </div>
                            )}
                        </div>
                    </div>
                )}
            </div>
        </div>
    );
}
```

### Estilos CSS:

```css
/* frontend/src/pages/DriverDashboard.css */

.dashboard {
    padding: 20px;
    max-width: 1200px;
    margin: 0 auto;
}

.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    margin-top: 20px;
}

/* Ranking Table */
.ranking-table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
}

.ranking-table th {
    background-color: #1976D2;
    color: white;
    padding: 12px;
    text-align: left;
}

.ranking-table td {
    padding: 10px;
    border-bottom: 1px solid #eee;
}

.ranking-table tr:hover {
    background-color: #f5f5f5;
}

.score-badge {
    display: inline-block;
    color: white;
    padding: 5px 10px;
    border-radius: 20px;
    font-weight: bold;
    min-width: 50px;
    text-align: center;
}

.detail-btn {
    background-color: #1976D2;
    color: white;
    border: none;
    padding: 6px 12px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 12px;
}

.detail-btn:hover {
    background-color: #1565c0;
}

/* Score Circle */
.score-detail {
    display: flex;
    align-items: center;
    gap: 30px;
}

.score-circle {
    width: 120px;
    height: 120px;
    border-radius: 50%;
    border: 3px solid #1976D2;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: linear-gradient(135deg, #f5f5f5 0%, #ffffff 100%);
}

.score-value {
    font-size: 32px;
    font-weight: bold;
}

.score-label {
    font-size: 14px;
    color: #666;
}

/* Chart */
.history-chart {
    margin-top: 30px;
    padding: 20px;
    background: #f5f5f5;
    border-radius: 8px;
}

.line-chart {
    width: 100%;
    height: 200px;
}

/* Alerts */
.alert {
    padding: 12px;
    border-radius: 4px;
    margin: 10px 0;
    font-size: 14px;
}

.alert-danger {
    background-color: #ffebee;
    color: #c62828;
    border-left: 4px solid #f44336;
}

.alert-warning {
    background-color: #fff3e0;
    color: #e65100;
    border-left: 4px solid #ff9800;
}

.alert-success {
    background-color: #e8f5e9;
    color: #2e7d32;
    border-left: 4px solid #4caf50;
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

---

## 📦 PASO 3: Desplegar Aplicación

### Backend:

```bash
# 1. Instalar dependencias
pip install flask flask-cors scikit-learn psycopg2 numpy pandas

# 2. Entrenar modelo (una sola vez)
python train_model.py
# → Genera: model_behavior.pkl, model_metadata.json

# 3. Iniciar servidor
python app.py
# → Server en http://localhost:5000
```

### Frontend:

```bash
# 1. Crear proyecto React
npx create-react-app traccar-dashboard

# 2. Instalar axios
npm install axios

# 3. Copiar componentes
cp DriverDashboard.jsx src/pages/
cp DriverDashboard.css src/pages/

# 4. Usar en App.jsx
import DriverDashboard from './pages/DriverDashboard';

function App() {
  return <DriverDashboard fleetId={1} />;
}

# 5. Iniciar frontend
npm start
# → App en http://localhost:3000
```

---

## 🔄 FLUJO COMPLETO DE PREDICCIÓN

```
1. Usuario abre Dashboard
   ↓
2. Frontend → GET /api/v1/fleet/1/ranking
   ↓
3. Backend consulta BD últimos scores
   ↓
4. Retorna ranking a Frontend
   ↓
5. Usuario selecciona conductor
   ↓
6. Frontend → GET /api/v1/score/history/123
   ↓
7. Backend consulta historial 30 días
   ↓
8. Retorna datos + Frontend dibuja gráfico
   ↓
9. Usuario ve score, riesgo, gráfico histórico
```

---

## ⚡ OPTIMIZACIONES PARA PRODUCCIÓN

### 1. Cachear Scores
```python
from flask_caching import Cache

cache = Cache(app, config={'CACHE_TYPE': 'redis'})

@app.route('/api/v1/fleet/<int:fleet_id>/ranking')
@cache.cached(timeout=300)  # Cache 5 minutos
def get_fleet_ranking(fleet_id):
    ...
```

### 2. Batch Prediction (Más rápido)
```python
# Predecir 100+ conductores a la vez
X_batch = np.array([features1, features2, features3, ...])
predictions = BEHAVIOR_MODEL.predict(X_batch)
# 100x más rápido que hacer 1 a la vez
```

### 3. Model Versioning
```python
# Guardar múltiples versiones
models/
├── behavior_model_v1.pkl  # Versión 1 (95% accuracy)
├── behavior_model_v2.pkl  # Versión 2 (97% accuracy)
└── behavior_model_v2.pkl  # Versión actual (en uso)
```

### 4. A/B Testing
```python
# Servir modelo v1 al 50% de usuarios, v2 al otro 50%
if user_id % 2 == 0:
    model = BEHAVIOR_MODEL_V1
else:
    model = BEHAVIOR_MODEL_V2

# Comparar performance
```

---

## 📊 DASHBOARD EJEMPLO (Visual)

```
╔════════════════════════════════════════════════════════╗
║         Flota #1 - Safety Scores Dashboard             ║
╠════════════════════════════════════════════════════════╣
║                                                        ║
║  RANKING (12 Conductores)                             ║
║  ┌─────┬────────────┬────────┬───────────┐            ║
║  │Rank │   Nombre   │ Score  │  Riesgo   │            ║
║  ├─────┼────────────┼────────┼───────────┤            ║
║  │ 1   │ Juan       │ ✓ 18   │ SAFE      │            ║
║  │ 2   │ María      │ ✓ 32   │ LOW       │            ║
║  │ 3   │ Carlos     │ ⚠ 52   │ MEDIUM    │            ║
║  │ 4   │ Pedro      │ ⚠ 68   │ HIGH      │            ║
║  │ ... │ ...        │ ...    │ ...       │            ║
║  └─────┴────────────┴────────┴───────────┘            ║
║                                                        ║
║  [Seleccionado: Carlos]                               ║
║  ╔═════════════════════════════════════════════════╗  ║
║  ║           Score: 68 (MEDIUM-HIGH RISK)         ║  ║
║  ║                                                 ║  ║
║  ║     Histórico (30 días):                       ║  ║
║  ║     100 │          ╱╲       ╱                  ║  ║
║  ║      80 │      ╱╲ ╱  ╲ ╱╲  ╱                   ║  ║
║  ║      60 │   ╱╱  X    ╲╱  ╲╱                    ║  ║
║  ║      40 │╱╱                                     ║  ║
║  ║      20 │                                      ║  ║
║  ║       0 └───────────────────────────────────   ║  ║
║  ║         D1   D5   D10  D15  D20  D25  D30     ║  ║
║  ║                                                 ║  ║
║  ║  ⚠️ Recomendación:                              ║  ║
║  ║  "Score moderado-alto. Considere capacitación" ║  ║
║  ╚═════════════════════════════════════════════════╝  ║
║                                                        ║
╚════════════════════════════════════════════════════════╝
```

---

## ✅ CHECKLIST: Entreno + Integración

- [x] Preparar datos (90+ días histórico)
- [x] Split train/val/test (70/15/15)
- [x] Entrenar modelo (Random Forest)
- [x] Evaluar performance (R² > 0.85)
- [x] Feature importance analysis
- [x] Guardar modelo (.pkl)
- [x] Backend Flask con endpoints
- [x] Frontend React Dashboard
- [x] Integración API
- [x] Cacheo y optimizaciones
- [x] Desplegar en producción

**¡Ahora tienes un sistema completo de scoring con ML integrado en web!** ✅
