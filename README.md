# Financial Recommendation Platform – Big Data 
## Overview
This project implements a **financial recommendation platform** as part of the Big Data 

## Features
- Loads and processes **24M+ price records** and asset metadata from CSV/JSON.
- Computes technical indicators:
  - **Return on Investment** (last 5 trading days)
  - **Volatility** (past 251 trading days)
- Filters assets by:
  - Volatility `< 4`
  - Price-to-Earnings ratio `< 25`
- Produces a **Top-5 ranking** of assets, returned as an `AssetRanking` object.
- Efficient batch processing using **Spark transformations** and **actions**.

---

## Project Structure
src/
├── main/java/
│ ├── assessedexercise/AssessedExercise.java # Main driver
│ ├── assessedexercise/Asset.java
│ ├── assessedexercise/AssetFeatures.java
│ ├── assessedexercise/AssetMetadata.java
│ ├── assessedexercise/AssetRanking.java
│ ├── assessedexercise/StockPrice.java
│ ├── assessedexercise/Returns.java
│ ├── assessedexercise/Volatility.java
│ ├── assessedexercise/utils/TimeUtil.java
│ └── ... (helpers: NullPriceFilter, PriceReaderMap, AssetMetadataPairing)
└── test/ (optional unit tests if added)


---

## Requirements
- **Java JDK 21.0.2**  
- **Apache Spark 4.0.0-preview2**  
- IDE: IntelliJ or Eclipse (set up as in tutorials)

Dataset files (not included in repo):
- `all_prices-noHead.csv` – daily prices (~2.4 GB)
- `stock_data.json` – asset metadata

---

## How to Run
1. Clone this repository and import it into your IDE as a Maven/Gradle or Java project.
2. Ensure `SPARK_HOME` is configured and Java 21 is selected.
3. Place the dataset files in a known path (e.g., `data/`).
4. In `AssessedExercise.java`, update the input file paths if necessary.
5. Build and run:
   ```bash
   mvn clean package   # or use IDE Build
   spark-submit --class assessedexercise.AssessedExercise target/<jarfile>.jar
  6.The application outputs an AssetRanking object containing the Top-5 assets.

Notes

All heavy computation runs in a distributed manner via Spark; only a small set (<5k) of records is collected to the driver at intermediate steps.

The reference implementation produced its result in ~31 s on an i7-12700 (SSD, 4 executor threads).

Rank #1 asset in the instructor’s solution: TOP Ships Inc (TOPS) (used for sanity check only).
