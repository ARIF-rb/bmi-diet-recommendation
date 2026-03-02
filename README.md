# BMI & Diet Recommendation App

A desktop application that calculates BMI and recommends personalized meal plans using K-Means clustering. Users input their age, weight, and height to receive diet suggestions tailored to breakfast, lunch, or dinner.

## Use Case

Individuals who want a quick, offline desktop tool to check their BMI and get food recommendations matched to their nutritional needs — without needing a web connection or account.

## Features

- Calculates BMI from user-entered weight (kg) and height (m)
- Filters food dataset by meal type (Breakfast / Lunch / Dinner)
- K-Means clusters foods by nutritional profile and recommends the best-match cluster
- Clean Tkinter GUI — no command-line interaction needed

## Tech Stack

| Layer | Tools |
|---|---|
| Language | Python 3.7+ |
| GUI | Tkinter (built-in) |
| Data Processing | pandas, NumPy |
| Machine Learning | scikit-learn (KMeans) |
| Data | Custom food CSV dataset |

## Prerequisites

- Python 3.7 or higher (Tkinter is included in standard Python on Windows/macOS)
- On **Linux**, install Tkinter separately if missing: `sudo apt-get install python3-tk`

## Installation

```bash
pip install pandas numpy scikit-learn
```

No additional setup — all data files (CSV) are included in the repository.

## Running

```bash
python finalgui.py
```

A window will open. Enter your age, weight, and height, select a meal type, and click the recommend button.

## How It Works

1. User enters **age**, **weight (kg)**, and **height (m)** in the GUI
2. Selects meal type: **Breakfast (1)**, **Lunch (2)**, or **Dinner (3)**
3. App filters food items from `input.csv` by the selected meal type
4. K-Means clustering groups foods by nutritional similarity
5. Recommended foods from the matching cluster are displayed in the GUI

## Project Structure

```
├── finalgui.py           # Main GUI application (run this)
├── gui (1).py            # Alternate GUI version
├── final_bmii.ipynb      # Jupyter notebook for BMI analysis
├── bmiiii_(1)[1].ipynb   # Additional BMI/clustering notebook
├── input.csv             # Food dataset with meal type labels
├── inputfin.csv          # Processed food data
├── modified_dataset.csv  # Cleaned dataset
└── final_bmii.zip        # Archived version
```

## Output & Results

After clicking recommend, the GUI displays:
- Calculated **BMI value** and **BMI category** (Underweight / Normal / Overweight / Obese)
- List of **recommended food items** for the selected meal type, matched by nutritional cluster

## Notes

- The food dataset (`input.csv`) covers common food items with calorie/macro labels — it is not a medical nutrition database
- K-Means cluster count is fixed; adjusting `n_clusters` in `finalgui.py` changes recommendation variety
- This app is for informational purposes only, not a substitute for professional dietary advice
