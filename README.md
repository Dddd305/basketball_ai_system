# Basketball AI Injury Prevention System (BAIPS)

Full-stack web application (PWA) for preventing non-contact basketball injuries, tracking basketball shoe cushioning degradation, and generating adaptive position-specific workouts.

**Live Demo:** https://basketball-ai-system.vercel.app/

## Key Features
- **Cumulative Fatigue Prediction (LSTM):** Recurrent neural network trained on 7-day telemetry windows (sleep duration, sRPE workload, session duration) to estimate injury/overtraining risk.
- **Hybrid HRV Post-Processing:** Dynamically adjusts the LSTM risk score when Heart Rate Variability (HRV, rMSSD) measurements are provided, while remaining fully functional if HRV data is skipped.
- **Footwear Cushioning Tracker:** Calculates remaining shoe lifespan in hours based on athlete weight, court surface (parquet, rubber/tartan, asphalt), and shoe specialization.
- **Adaptive Drill Engine:** Generates recovery protocols or position-specific basketball drills (`PG`, `SG`, `SF`, `PF`, `C`) based on current fatigue risk.
- **Offline-Ready PWA:** Built with Vue.js 3 and Service Workers so athletes can log sessions directly on the court without stable internet access.

## Tech Stack
- **ML / Data:** Python, TensorFlow / Keras, Scikit-learn, NumPy, Pandas
- **Backend:** FastAPI, SQLAlchemy, PostgreSQL, Pydantic, JWT Auth (`bcrypt`)
- **Frontend:** Vue.js 3, Pinia, Vue Router, Vite PWA

## Project Structure

```text
basketball_ai_system/
├── train_lstm.py            # Synthetic dataset generation & LSTM model training
├── basketball_lstm.keras    # Trained LSTM model weights
├── scaler.pkl               # Fitted MinMaxScaler for telemetry normalization
├── main.py                  # FastAPI endpoints & inference pipeline
├── models.py                # SQLAlchemy ORM models
├── schemas.py               # Pydantic validation schemas
├── database.py              # PostgreSQL connection & pooling setup
└── frontend/                # Vue.js 3 Progressive Web App
```
