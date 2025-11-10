# ETL Workshop 3 - World Happiness Predictions

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-7.5.0-black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)

A complete ETL (Extract, Transform, Load) pipeline with **real-time data streaming** using Apache Kafka and **Machine Learning predictions** for the World Happiness Report dataset (2015-2019).

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Data Pipeline](#data-pipeline)
- [Machine Learning Model](#machine-learning-model)
- [Database Schema](#database-schema)
- [Visualization & Analytics](#visualization--analytics)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

---

## 🌍 Overview

This project demonstrates a complete **Data Engineering and Machine Learning pipeline** that:

1. **Extracts** World Happiness Report data from multiple CSV files (2015-2019)
2. **Transforms** data through cleaning, feature engineering, and preprocessing
3. **Streams** data in real-time using Apache Kafka
4. **Predicts** happiness scores using a trained Random Forest regression model
5. **Loads** predictions into a PostgreSQL data warehouse
6. **Visualizes** results using Looker Studio dashboards

The pipeline processes **235 test records** with a trained model achieving **R² = 0.866** (86.6% variance explained).

---

## 🏗️ Architecture

```mermaid
graph TB
    subgraph Sources[" Data Sources "]
        CSV1[2015.csv]
        CSV2[2016.csv]
        CSV3[2017.csv]
        CSV4[2018.csv]
        CSV5[2019.csv]
    end

    CSV1 & CSV2 & CSV3 & CSV4 & CSV5 --> Extract

    Extract[Extract Data<br/>whr_extraction.py]
    Transform[Transform Data<br/>whr_transformation.py]
    Preprocess[Preprocessing<br/>whr_preprocessing.py]
    Training[ML Training<br/>02-model_training.ipynb]
    Producer[Kafka Producer<br/>kafka/producer.py]
    Model[(rf_model.pkl<br/>2.4 MB)]
    Kafka[Kafka Topic<br/>whr_kafka_topic]
    Consumer[Kafka Consumer<br/>kafka/consumer.py]
    Predict[ML Prediction<br/>Random Forest]
    Load[Load to DB<br/>whr_loading.py]
    DB[(PostgreSQL<br/>whr_predictions)]
    Looker[Looker Studio]
    Metrics[Model Metrics<br/>03-metrics.ipynb]

    Extract --> Transform
    Transform --> Preprocess
    Preprocess --> Training
    Preprocess --> Producer
    Training --> Model
    Producer --> Kafka
    Kafka --> Consumer
    Model -.-> Consumer
    Consumer --> Predict
    Predict --> Load
    Load --> DB
    DB --> Looker
    DB --> Metrics

    style Extract fill:#4285F4,stroke:#1967D2,stroke-width:2px,color:#fff
    style Transform fill:#34A853,stroke:#0F9D58,stroke-width:2px,color:#fff
    style Preprocess fill:#FBBC04,stroke:#F9AB00,stroke-width:2px,color:#000
    style Training fill:#EA4335,stroke:#C5221F,stroke-width:2px,color:#fff
    style Producer fill:#FF6F00,stroke:#E65100,stroke-width:2px,color:#fff
    style Kafka fill:#000,stroke:#333,stroke-width:3px,color:#fff
    style Consumer fill:#FF6F00,stroke:#E65100,stroke-width:2px,color:#fff
    style Predict fill:#9C27B0,stroke:#7B1FA2,stroke-width:2px,color:#fff
    style Load fill:#00897B,stroke:#00695C,stroke-width:2px,color:#fff
    style DB fill:#1976D2,stroke:#0D47A1,stroke-width:2px,color:#fff
    style Looker fill:#4285F4,stroke:#1967D2,stroke-width:2px,color:#fff
    style Model fill:#F4B400,stroke:#F09300,stroke-width:2px,color:#000
    style Metrics fill:#34A853,stroke:#0F9D58,stroke-width:2px,color:#fff
```

---

## ✨ Features

- **Real-time Data Streaming**: Apache Kafka producer/consumer architecture
- **ETL Pipeline**: Complete extract, transform, and load workflow
- **Machine Learning**: Random Forest regression model for happiness prediction
- **Data Warehouse**: PostgreSQL database with structured prediction storage
- **Exploratory Data Analysis**: Jupyter notebooks with visualizations
- **Model Evaluation**: Comprehensive metrics (R², MSE, MAE)
- **Business Intelligence**: Looker Studio dashboards with interactive visualizations
- **Containerized Services**: Docker Compose for Kafka and Zookeeper
- **Dependency Management**: Poetry for Python package management

---

## 🛠️ Tech Stack

### Core Technologies
- **Python 3.10+**: Primary programming language
- **Apache Kafka 7.5.0**: Message streaming platform
- **PostgreSQL**: Relational database for data warehouse
- **Docker & Docker Compose**: Container orchestration

### Python Libraries
- **Data Processing**: `pandas`, `numpy`
- **Machine Learning**: `scikit-learn`, `joblib`
- **Database**: `SQLAlchemy`, `psycopg2-binary`
- **Streaming**: `kafka-python-ng`
- **Visualization**: `matplotlib`, `seaborn`, `plotly`
- **Utilities**: `python-dotenv`, `country-converter`

### Analytics & BI
- **Looker Studio**: Dashboard creation and data visualization
- **Jupyter Notebooks**: Interactive data analysis

---

## 📦 Prerequisites

Before running this project, ensure you have:

- **Python 3.10+** installed
- **Poetry** for dependency management
- **Docker & Docker Compose** for containerized services
- **PostgreSQL** database (can be remote)
- **Git** for version control

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/danielavillacorte/etl-workshop-3.git
cd etl-workshop-3
```

### 2. Install Poetry

**macOS/Linux:**
```bash
brew install poetry
```

**Windows:**
```bash
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
```

### 3. Install Dependencies

```bash
poetry install
```

### 4. Configure Environment Variables

Create a `.env` file in the `env/` directory:

```bash
# env/.env
PG_HOST=your-postgresql-host
PG_PORT=5432
PG_USER=your-username
PG_PASSWORD=your-password
PG_DATABASE=bd_workshop
```

### 5. Start Docker Services

```bash
# Start Kafka and Zookeeper
docker-compose up -d

# Verify containers are running
docker ps
```

### 6. Create Kafka Topic

```bash
docker exec -it kafka_docker kafka-topics --create \
  --topic whr_kafka_topic \
  --bootstrap-server localhost:9092

# Verify topic creation
docker exec -it kafka_docker kafka-topics --list --bootstrap-server localhost:9092
```

### 7. Configure Jupyter Kernel (Optional)

```bash
poetry run python -m ipykernel install --user --name=etl-workshop-3
```

---

## 📖 Usage

### Step 1: Exploratory Data Analysis

Open and run the EDA notebook:

```bash
poetry run jupyter notebook notebooks/01-EDA.ipynb
```

**What it does:**
- Loads data from 2015-2019 CSV files
- Performs data cleaning and validation
- Creates visualizations (distributions, correlations, trends)
- Analyzes happiness score patterns by continent and year

### Step 2: Train Machine Learning Model

Run the model training notebook:

```bash
poetry run jupyter notebook notebooks/02-model_training.ipynb
```

**What it does:**
- Preprocesses features (creates dummy variables)
- Splits data into train/test sets (70/30)
- Trains three models: Linear Regression, Random Forest, Gradient Boosting
- Selects best model (Random Forest with R² = 0.866)
- Saves trained model to `model/rf_model.pkl`

**Model Performance:**
```
Random Forest Regression:
├─ R² Score: 0.8656 (86.56% variance explained)
├─ Mean Squared Error: 0.1695
├─ Mean Absolute Error: ~0.32
└─ Number of Trees: 50
```

### Step 3: Run Kafka Producer

In a **new terminal**, start the producer:

```bash
poetry run python kafka/producer.py
```

**What it does:**
- Extracts data from CSV files
- Transforms and preprocesses data
- Streams 235 records to Kafka topic `whr_kafka_topic`
- Sends 1 message per second

**Expected Output:**
```
05/11/2024 12:32:45 PM Starting the Producer script.
05/11/2024 12:32:45 PM Extracting data from CSV files.
05/11/2024 12:32:46 PM Data transformation: Normalizing columns...
05/11/2024 12:32:47 PM Streaming data to Kafka topic.
...
05/11/2024 12:36:57 PM Producer script completed. 235 messages sent.
```

### Step 4: Run Kafka Consumer

In **another terminal**, start the consumer:

```bash
poetry run python kafka/consumer.py
```

**What it does:**
- Consumes messages from Kafka topic
- Loads Random Forest model
- Makes happiness score predictions
- Loads predictions to PostgreSQL table `whr_predictions`

**Expected Output:**
```
05/11/2024 12:32:50 PM Starting the Consumer script.
05/11/2024 12:32:51 PM Consuming messages from the Kafka topic.
05/11/2024 12:37:00 PM Machine Learning: Loading the Random Forest model.
05/11/2024 12:37:01 PM Machine Learning: Making predictions...
05/11/2024 12:37:02 PM Data Loading: Loading predictions into the database.
05/11/2024 12:37:05 PM Consumer script completed. 235 records loaded.
```

### Step 5: Evaluate Model Performance

Run the metrics notebook:

```bash
poetry run jupyter notebook notebooks/03-metrics.ipynb
```

**What it does:**
- Reads predictions from PostgreSQL database
- Calculates evaluation metrics (R², MSE, MAE, Explained Variance)
- Creates visualizations:
  - Prediction vs Real Value scatter plot
  - Average happiness by continent comparison
  - Feature importance chart

### Step 6: Create Visualizations in Looker Studio

1. Go to [Looker Studio](https://lookerstudio.google.com/)
2. Create a new report
3. Connect to PostgreSQL data source using credentials from `env/.env`
4. Select table: `whr_predictions`
5. Create visualizations (see [Visualization & Analytics](#visualization--analytics))

---

## 📁 Project Structure

```
etl-workshop-3/
├── data/                          # Raw CSV data files
│   ├── 2015.csv
│   ├── 2016.csv
│   ├── 2017.csv
│   ├── 2018.csv
│   ├── 2019.csv
│   └── world_happiness_report.csv # Consolidated dataset
│
├── notebooks/                     # Jupyter notebooks for analysis
│   ├── 01-EDA.ipynb              # Exploratory Data Analysis
│   ├── 02-model_training.ipynb   # ML model training
│   └── 03-metrics.ipynb          # Model evaluation
│
├── src/                          # Source code modules
│   ├── extract/
│   │   └── whr_extraction.py     # Data extraction from CSV
│   ├── transform/
│   │   ├── whr_transformation.py # Data transformation
│   │   └── whr_preprocessing.py  # Feature preprocessing
│   ├── load/
│   │   └── whr_loading.py        # Load data to database
│   ├── services/
│   │   └── kafka.py              # Kafka producer/consumer
│   └── database/
│       └── db_operations.py      # Database operations
│
├── kafka/                        # Kafka scripts
│   ├── producer.py               # Streams data to Kafka
│   └── consumer.py               # Consumes data and predicts
│
├── utils/                        # Utility functions
│   ├── transformation_utils.py   # Data transformation helpers
│   ├── preprocessing_utils.py    # Preprocessing helpers
│   └── df_analytics_utils.py     # Analytics helpers
│
├── model/                        # Trained ML models
│   └── rf_model.pkl              # Random Forest model (2.4 MB)
│
├── env/                          # Environment configuration
│   └── .env                      # Database credentials
│
├── docker-compose.yml            # Docker services configuration
├── pyproject.toml                # Poetry dependencies
├── poetry.lock                   # Locked dependencies
├── README.md                     # This file
```

---

## 🔄 Data Pipeline

### Extract Phase
**Module:** `src/extract/whr_extraction.py`

- Reads CSV files from `data/` directory (2015-2019)
- Concatenates all years into a single DataFrame
- Returns raw data for transformation

### Transform Phase
**Module:** `src/transform/whr_transformation.py`

- **Column Normalization**: Standardizes column names across years
- **Feature Engineering**: Adds `year` and `continent` columns
- **Missing Value Handling**: Fills nulls with median/mode
- **Data Type Conversion**: Ensures proper dtypes

### Preprocessing Phase
**Module:** `src/transform/whr_preprocessing.py`

- **Dummy Variables**: One-hot encoding for continents
- **Train/Test Split**: 70% train, 30% test (stratified by year)
- **Feature Selection**: Drops non-predictive columns (`country`, `happiness_rank`)

### Stream Phase
**Module:** `src/services/kafka.py`

**Producer:**
- Serializes DataFrame rows to JSON
- Sends to Kafka topic with 1-second intervals
- Returns count of messages sent

**Consumer:**
- Listens to Kafka topic
- Collects messages with 3-second timeout
- Returns list of JSON messages

### Predict Phase
**Module:** `kafka/consumer.py`

- Loads trained model (`model/rf_model.pkl`)
- Makes predictions on streamed data
- Adds `predicted_happiness_score` column

### Load Phase
**Modules:** `src/load/whr_loading.py`, `src/database/db_operations.py`

- Creates PostgreSQL table `whr_predictions`
- Infers column types from DataFrame
- Uses `id` as primary key
- Loads data with `if_exists='replace'`

---

## 🤖 Machine Learning Model

### Model Selection Process

Three models were trained and evaluated:

| Model | R² Score | MSE | Selection |
|-------|----------|-----|-----------|
| **Linear Regression** | 0.7823 | 0.2756 | ❌ |
| **Random Forest** | **0.8656** | **0.1695** | ✅ **Selected** |
| **Gradient Boosting** | 0.8534 | 0.1854 | ❌ |

**Winner:** Random Forest with 50 estimators

### Model Features

**Input Features (14 total):**
- Numerical: `economy`, `health`, `social_support`, `freedom`, `corruption_perception`, `generosity`, `year`
- Categorical (dummy): `continent_Africa`, `continent_Asia`, `continent_Central_America`, `continent_Europe`, `continent_North_America`, `continent_Oceania`, `continent_South_America`

**Target Variable:**
- `happiness_score` (continuous, range: 2.5 - 7.8)

### Feature Importance (Top 5)

1. **Economy** (GDP per capita): 35%
2. **Social Support** (family): 22%
3. **Health** (life expectancy): 18%
4. **Freedom** (life choices): 12%
5. **Corruption Perception**: 8%

### Model Performance Metrics

```python
R² Score: 0.8656
  → Model explains 86.56% of variance in happiness scores

Mean Squared Error (MSE): 0.1695
  → Average squared difference between predicted and actual

Mean Absolute Error (MAE): ~0.32
  → On average, predictions are off by 0.32 happiness points

Explained Variance: 0.8666
  → Model captures 86.66% of data patterns
```

---

## 🗄️ Database Schema

### Table: `whr_predictions`

Stored in PostgreSQL database `bd_workshop`.

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `id` | INTEGER (PK) | Unique record identifier | 33, 286, 419 |
| `year` | INTEGER | Year of measurement | 2015, 2016, 2017 |
| `economy` | FLOAT | GDP per capita (normalized) | 1.278, 0.916 |
| `health` | FLOAT | Life expectancy (normalized) | 0.647, 0.790 |
| `social_support` | FLOAT | Family support (normalized) | 1.426, 0.817 |
| `freedom` | FLOAT | Freedom of choice (normalized) | 0.580, 0.419 |
| `corruption_perception` | FLOAT | Trust in government | 0.031, 0.032 |
| `generosity` | FLOAT | Charitable giving | 0.262, 0.300 |
| `continent_Africa` | BOOLEAN | Is from Africa | true, false |
| `continent_Asia` | BOOLEAN | Is from Asia | true, false |
| `continent_Central_America` | BOOLEAN | Is from Central America | false |
| `continent_Europe` | BOOLEAN | Is from Europe | true, false |
| `continent_North_America` | BOOLEAN | Is from North America | false |
| `continent_Oceania` | BOOLEAN | Is from Oceania | false |
| `continent_South_America` | BOOLEAN | Is from South America | false |
| `happiness_score` | FLOAT | **Actual happiness score** | 6.635, 6.078 |
| `predicted_happiness_score` | FLOAT | **Model prediction** | 6.277, 5.808 |

**Total Records:** 235 (test set)

### Example Query

```sql
-- Top 10 best predictions
SELECT
    id,
    year,
    happiness_score AS actual,
    predicted_happiness_score AS predicted,
    ABS(happiness_score - predicted_happiness_score) AS error
FROM whr_predictions
ORDER BY error ASC
LIMIT 10;
```

---

## 📊 Visualization & Analytics

### Looker Studio Dashboard

The project includes a comprehensive dashboard with the following visualizations:

#### 1. **KPIs (Top Section)**
- Total Predictions: 235
- Mean Absolute Error (MAE): 0.32
- Mean Squared Error (MSE): 0.17
- Average Real Happiness: 5.47

#### 2. **Scatter Plot: Prediction vs Real Value** ⭐
- X-axis: Actual happiness score
- Y-axis: Predicted happiness score
- Trend line: Ideal prediction line (y = x)
- **Insight**: Points close to diagonal = accurate predictions

#### 3. **Error Distribution Bar Chart** ⭐
- Shows frequency of errors by range
- Color coding:
  - 🟢 Green (0.0-0.2): Excellent predictions (115 records, 49%)
  - 🟡 Yellow (0.2-0.6): Good predictions (69 records, 29%)
  - 🔴 Red (0.6-1.0+): Poor predictions (51 records, 22%)

#### 4. **Average Happiness by Continent** ⭐
- Grouped bar chart comparing Real vs Predicted
- Shows model performance across continents
- **Insight**: Model performs well across all continents

#### 5. **Top 10 Worst Predictions Table**
- Sorted by highest error
- Conditional formatting (red for high error)
- Includes: ID, Continent, Year, Real, Predicted, Error

#### 6. **Top 10 Best Predictions Table**
- Sorted by lowest error
- Conditional formatting (green for low error)
- Shows most accurate predictions

#### 7. **Error Trends by Year (Line Chart)**
- Shows if model performance varies by year
- X-axis: Year (2015-2019)
- Y-axis: Average absolute error

### Creating Calculated Fields in Looker

```sql
-- Field: continent
CASE
  WHEN continent_Africa = true THEN "Africa"
  WHEN continent_Asia = true THEN "Asia"
  WHEN continent_Europe = true THEN "Europe"
  WHEN continent_North_America = true THEN "North America"
  WHEN continent_Central_America = true THEN "Central America"
  WHEN continent_South_America = true THEN "South America"
  WHEN continent_Oceania = true THEN "Oceania"
  ELSE "Unknown"
END

-- Field: absolute_error
ABS(happiness_score - predicted_happiness_score)

-- Field: error_range (for histogram)
CASE
  WHEN ABS(happiness_score - predicted_happiness_score) < 0.2 THEN "0.0 - 0.2"
  WHEN ABS(happiness_score - predicted_happiness_score) < 0.4 THEN "0.2 - 0.4"
  WHEN ABS(happiness_score - predicted_happiness_score) < 0.6 THEN "0.4 - 0.6"
  WHEN ABS(happiness_score - predicted_happiness_score) < 0.8 THEN "0.6 - 0.8"
  WHEN ABS(happiness_score - predicted_happiness_score) < 1.0 THEN "0.8 - 1.0"
  ELSE "1.0+"
END
```

---

## 📈 Results

### Model Performance Summary

- **235 predictions** made on test set
- **R² = 0.866**: Model explains 86.6% of variance
- **MAE = 0.32**: Average error of 0.32 happiness points
- **49% of predictions** have error < 0.2 (excellent)
- **Only 1.7%** have error > 1.0

### Key Insights

1. **Most Important Features:**
   - Economy (GDP) is the strongest predictor
   - Social support and health are also critical
   - Generosity has minimal impact

2. **Continental Patterns:**
   - Europe and North America have highest happiness
   - Africa has lowest but model predicts accurately
   - No systematic bias by continent

3. **Temporal Trends:**
   - Model performs consistently across years (2015-2019)
   - No significant drift in prediction quality

4. **Error Analysis:**
   - Model tends to slightly underestimate very happy countries
   - Most errors are random, indicating good model fit
   - Outliers are from countries with unique circumstances

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Authors

- **Daniela Marin** - *Initial work* - [daniela.marin_vil@uao.edu.co](mailto:daniela.marin_vil@uao.edu.co)

---

## 🙏 Acknowledgments

- World Happiness Report dataset providers
- Apache Kafka and Confluent for streaming platform
- scikit-learn for machine learning tools
- PostgreSQL for database management
- Poetry for dependency management

---

## 📞 Support

For questions or issues, please:
- Open an issue in the GitHub repository
- Contact: daniela.marin_vil@uao.edu.co

---

**Last Updated:** November 2024
