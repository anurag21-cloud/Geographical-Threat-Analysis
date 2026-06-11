# Geographical Threat Analysis System (GTAS)

This project contains a complete Jupyter Notebook for a Geographical Threat Analysis System.

The dataset now includes all Indian states and union territories represented by capitals or major cities, extra popular Indian cities, and popular international city/state/country locations.

## Files

- `GTAS_Geographical_Threat_Analysis_System.ipynb` - main notebook
- `Global_Natural_Disaster_Risk_Prediction.ipynb` - global natural disaster risk prediction notebook
- `gtas_locations_dataset.csv` - expanded India and international location dataset
- `requirements.txt` - Python packages needed to run the project
- `threat_map.html` - generated after running the final notebook cell
- `global_disaster_risk_map.html` - generated after running the disaster prediction map cell
- `global_disaster_risk_predictions.csv` - generated after running the export cell

## How to Run

1. Open `GTAS_Geographical_Threat_Analysis_System.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.
2. If any package is missing, run this in a notebook cell: `%pip install pandas numpy matplotlib folium ipython`.
3. Restart the kernel.
4. Run all cells from top to bottom.
5. The Folium map appears directly inside the notebook using `display(threat_map)`.

## Main Features

- Loads an expanded CSV dataset with country, state/province, and city columns
- Handles missing numerical values
- Normalizes numerical data to a 0-1 scale
- Calculates a weighted threat index
- Classifies cities as Low, Medium, High, or Critical risk
- Shows a top-25 bar chart of threat scores
- Displays an interactive clustered Folium map inside the notebook

## Global Natural Disaster Prediction

Open `Global_Natural_Disaster_Risk_Prediction.ipynb` to estimate worldwide natural disaster risk.

It predicts:

- Earthquake risk
- Flood risk
- Drought risk
- Cyclone / storm risk
- Heatwave risk
- Landslide risk
- Most likely disaster type
- Overall disaster risk level
