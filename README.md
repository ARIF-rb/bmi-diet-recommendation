# BMI & Diet Recommendation App

A desktop application that calculates BMI and recommends personalized meal plans using K-Means clustering. Users input their age, weight, and height to receive diet suggestions for breakfast, lunch, or dinner.

## Tech Stack

- **Python** — Tkinter (GUI), pandas, NumPy
- **Machine Learning** — scikit-learn KMeans clustering
- **Data** — Custom food dataset (CSV)

## Project Structure

```
├── finalgui.py           # Main GUI application (Tkinter)
├── gui (1).py            # Alternate GUI version
├── final_bmii.ipynb      # Jupyter notebook for BMI analysis
├── bmiiii_(1)[1].ipynb   # Additional BMI notebook
├── input.csv             # Food dataset with meal type labels
├── inputfin.csv          # Processed food data
├── modified_dataset.csv  # Cleaned dataset
└── final_bmii.zip        # Archived version
```

## How It Works

1. User enters age, weight (kg), and height (m) via the GUI
2. Selects meal type: Breakfast (1), Lunch (2), or Dinner (3)
3. The app filters food items by meal type from the dataset
4. K-Means clustering groups foods by nutritional profile
5. Recommended foods are displayed based on the user's cluster

## Running the App

```bash
pip install pandas numpy scikit-learn
python finalgui.py
```
