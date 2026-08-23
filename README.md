# Car Ex-Showroom Price Analysis

An end-to-end **data cleaning and exploratory data analysis (EDA)** project using Python to investigate how vehicle specifications and features relate to ex-showroom car prices.

## Project Overview

The dataset contains a large number of automotive attributes covering vehicle specifications, performance, dimensions, fuel information, safety features, and comfort/technology features.

The project focuses on turning a raw, inconsistent automotive dataset into an analysis-ready dataset and then using exploratory analysis to identify patterns and relationships with **Ex-Showroom Price**.

> **Important:** The original notebook describes machine-learning/model-building as a project goal, but the uploaded notebook itself concludes with exploratory data analysis. This repository therefore presents the work accurately as a **data cleaning + EDA project**. Model building can be added as a future enhancement.

## Objectives

- Understand the structure and quality of the raw automotive dataset
- Identify missing and inconsistent values
- Clean and standardize important columns
- Convert text-based measurements into usable numerical values
- Explore relationships between car specifications and price
- Identify price patterns across manufacturers, fuel types, body types, and other features
- Communicate analytical findings through visualizations and written inferences

## Project Workflow

1. Import Python libraries
2. Load the dataset
3. Understand the data
4. Identify missing values and inconsistencies
5. Clean and transform automotive attributes
6. Standardize units for numerical features
7. Perform exploratory data analysis
8. Visualize relationships between car features and ex-showroom price
9. Summarize key findings

## Data Cleaning Highlights

The notebook includes cleaning work across several important areas, including:

- Cleaning and reconciling **Make** and **Model** values
- Handling missing manufacturer/model information
- Cleaning price values
- Standardizing **Power** values into horsepower
- Standardizing **Torque** values into Newton-metres
- Processing dimensions and other measurements
- Handling missing values across automotive attributes
- Identifying and removing extreme price outliers for better EDA

## Exploratory Analysis

The notebook investigates the relationship between price and:

- Displacement
- Power
- Torque
- Height, Length and Width
- Kerb Weight
- Wheelbase
- Fuel Tank Capacity
- Mileage
- Ground Clearance
- Boot Space
- Cylinders
- Doors
- Valves per Cylinder
- Seating Capacity
- Number of Airbags
- Instrumentation types
- Fuel Type
- Power Steering
- Emission Norm
- Drivetrain
- Body Type
- Engine Location
- Cylinder Configuration
- Keyless Entry
- Seats Material
- Seat Height Adjustment
- Adjustable Steering
- Parking Assistance
- Car Manufacturer

## Key Findings

Based on the exploratory analysis in the notebook:

- **Rolls-Royce, Ferrari and Bentley** appear among the most expensive manufacturers by average ex-showroom price.
- **Bajaj, Datsun and Premier** appear among the least expensive manufacturers by average price.
- **Displacement, Power and Torque** show strong positive relationships with car price in the explored data.
- **Kerb Weight, Wheelbase and Fuel Tank Capacity** show positive relationships with price.
- Mileage shows a negative relationship with price in the explored dataset.
- Cylinder count shows a strong positive relationship with price.
- Some feature categories have very few observations, so their comparisons should be interpreted cautiously.

These are exploratory observations from the dataset and should not be interpreted as causal conclusions.

## Technologies Used

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis environment |

## Repository Structure

```text
car-ex-showroom-price-analysis/
│
├── Car_Ex_Showroom_Price_Analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## Dataset

The project uses the **Ex-Showroom Price** dataset referenced in the original notebook.

Dataset source:
https://www.kaggle.com/datasets/harmeetsingh07/exshowroom-price

The CSV is intentionally not bundled in this repository package. Download the dataset from the source above and place the CSV at:

```text
data/cars_engage_2022.csv
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/car-ex-showroom-price-analysis.git
cd car-ex-showroom-price-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

Place the downloaded CSV here:

```text
data/cars_engage_2022.csv
```

### 4. Open the notebook

```bash
jupyter notebook
```

Then open:

```text
Car_Ex_Showroom_Price_Analysis.ipynb
```

## Future Enhancements

- Build a regression model to predict ex-showroom price
- Compare multiple regression algorithms
- Use appropriate train/test splitting and cross-validation
- Evaluate models using MAE, RMSE and R²
- Perform feature engineering and feature selection
- Create a Power BI dashboard for business-facing analysis

## Author

**Shantanu Bist**

Data Analytics learner focused on **Python, SQL, Excel and Power BI**.

