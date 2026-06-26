## Used Cars Pricing Prediction
###  Objective

The primary objective of this project is to do exploratory data analysis (EDA) on a used cars dataset to identify the factors that most influence vehicle prices. Then develop model, evaluate and refine them. 

### Project Workflow

- Perform data cleaning by correcting data types and handling missing values.
- Standardize inconsistent categorical values.
- **Normalize numerical features** using Simple Feature Scaling.
- Create binned features for grouped analysis.
- Apply **One-Hot Encoding** to convert categorical variables into indicator variables.
- Perform Exploratory Data Analysis (EDA) using statistical summaries and visualizations.
- Analyze relationships between numerical and categorical features and the **target variable** (`price`).
- Identify the features that have the greatest impact on used car prices.
- **Model Developement** (linear regression, polynomial regression)
- Model evaluation and refinement
- building basic training pipeline

---

### Dataset Information

The dataset contains technical specifications and manufacturing details of used automobiles used to analyze factors affecting vehicle prices.

| Feature | Description | Data Type |
|---------|-------------|-----------|
| `symboling` | Insurance risk rating | Integer |
| `normalized-losses` | Normalized average loss payment | Integer |
| `make` | Manufacturer | Categorical |
| `fuel-type` | Fuel type (Gas/Diesel) | Categorical |
| `aspiration` | Aspiration type (Standard/Turbo) | Categorical |
| `num-of-doors` | Number of doors | Categorical |
| `body-style` | Vehicle body style | Categorical |
| `drive-wheels` | Drive wheel type | Categorical |
| `engine-location` | Engine placement | Categorical |
| `wheel-base` | Wheelbase length | Float |
| `length` | Vehicle length | Float |
| `width` | Vehicle width | Float |
| `height` | Vehicle height | Float |
| `curb-weight` | Vehicle weight | Integer |
| `engine-type` | Engine configuration | Categorical |
| `num-of-cylinders` | Number of cylinders | Categorical |
| `engine-size` | Engine displacement | Integer |
| `fuel-system` | Fuel delivery system | Categorical |
| `bore` | Cylinder bore diameter | Float |
| `stroke` | Piston stroke length | Float |
| `compression-ratio` | Engine compression ratio | Float |
| `horsepower` | Engine horsepower | Integer |
| `peak-rpm` | Maximum engine RPM | Integer |
| `city-mpg` | City fuel efficiency | Integer |
| `highway-mpg` | Highway fuel efficiency | Integer |
| `price` | Selling price of the vehicle (Target Variable) | Float |

---
*practice project*
- Statistical Summaries & Data Visualization
```
