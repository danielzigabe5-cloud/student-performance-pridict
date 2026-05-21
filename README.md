# student-performance-prediction

Student performance prediction project with machine learning, a Flask API, and a Streamlit UI.

## Project files

- `app.py` - Streamlit web application for student outcome prediction, analytics, and dashboard interaction.
- `flask_api.py` - Flask REST API exposing prediction and health endpoints for the trained model.
- `train_model.py` - Training script that generates data, trains the model(s), and saves model artifacts in `models/`.
- `test_api.py` - Simple API test client that validates the Flask endpoints with sample requests.
- `docker-compose.yml` - Docker Compose configuration to run project services together.
- `run.sh` - Shell script for launching the application or related services.
- `file.csv` - Example data file included in the repository.
- `iris.csv` - Iris dataset file included for experiments or analysis.
- `models/` - Directory containing saved model files, scalers, and preprocessing artifacts.
- `student_model.pkl` - Pretrained model artifact stored at repository root.
- `cscs.ipynb` - Jupyter notebook for exploratory analysis or model experiments.
- `Machine Learning.ipynb` - Another Jupyter notebook for machine learning exploration and experimentation.

## Usage

1. Install dependencies:
   ```powershell
   pip install streamlit flask flask-cors pandas scikit-learn joblib plotly streamlit-option-menu requests
   ```

2. Train models:
   ```powershell
   python train_model.py
   ```

3. Run the Flask API:
   ```powershell
   python flask_api.py
   ```

4. Test the API:
   ```powershell
   python test_api.py
   ```

5. Run the Streamlit app:
   ```powershell
   streamlit run app.py
   ```

## Notes

- The `models/` folder stores saved model files.
- The Flask API expects model artifacts to be available in `models/`.
- The Streamlit app provides a user-facing interface for predictions and analytics.
