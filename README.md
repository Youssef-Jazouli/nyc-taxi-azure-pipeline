# NYC Taxi Azure Pipeline

An **Azure Data Factory (ADF)** pipeline that ingests NYC Yellow Taxi trip data from the public NYC TLC dataset, cleans and transforms it, and loads it into a star-schema data warehouse in Azure SQL Database for analytics.

This repository is a **git-integrated ADF factory export** — the JSON files here define pipelines, data flows, datasets, and linked services exactly as they exist in the live Data Factory instance (`data-factory-ayoub`), and can be published directly back to Azure via ADF's Git integration.

## Architecture

```mermaid
flowchart LR
    A[NYC TLC Open Data\nHTTP - CloudFront] -->|Copy data| B[(ADLS Gen2\nraw / trip-data)]
    B -->|Mapping Data Flow\ndf_raw_to_curated| C[(ADLS Gen2\ncurated / trip-data\nParquet)]
    C -->|df_dim_payment| D[(Azure SQL DB\nDim_Payment)]
    C --> E[(Azure SQL DB\nFact_Trips)]
    C --> F[(Azure SQL DB\nDim_Date)]
    C --> G[(Azure SQL DB\nDim_Location)]
```

**Flow summary:**
1. **Extract** — `pl_web_to_raw` copies a monthly Yellow Taxi Parquet file from the NYC TLC public endpoint (`https://d37ci6vzurychx.cloudfront.net/trip-data/...`) straight into the `raw` container of Azure Data Lake Storage Gen2.
2. **Transform (raw → curated)** — the `df_raw_to_curated` mapping data flow selects the trip columns, casts types (timestamps, ints), derives new fields (`Revenue`, `pickup_hour`, `trip_duration`), fills nulls, and filters out invalid/outlier records before writing curated Parquet back to ADLS.
3. **Load (curated → warehouse)** — downstream data flows (e.g. `df_dim_payment`) read the curated Parquet and upsert dimension/fact tables in an Azure SQL Database, producing a star schema ready for reporting/BI.

## Repository structure

```
├── factory/                       # Data Factory instance definition
│   └── data-factory-ayoub.json
├── linkedService/                 # Connections to external systems
│   ├── ls_http_nyc.json           # NYC TLC open data (HTTP, anonymous)
│   ├── ls_adls.json               # Azure Data Lake Storage Gen2
│   └── ls_sql.json                # Azure SQL Database
├── dataset/                       # Reusable dataset definitions
│   ├── ds_http_yellow_taxi.json   # Source Parquet file (NYC TLC)
│   ├── ds_raw_yellow_taxi.json    # Raw zone (ADLS)
│   ├── ds_curated_parquet.json    # Curated zone (ADLS)
│   ├── ds_sql_dim_date.json
│   ├── ds_sql_dim_location.json
│   ├── ds_sql_dim_payment.json
│   └── ds_sql_fact_trips.json
├── dataflow/                      # Mapping Data Flows (transformation logic)
│   ├── df_raw_to_curated.json     # Clean, cast, derive, filter
│   └── df_dim_payment.json        # Build the Dim_Payment dimension
├── pipeline/
│   └── pl_web_to_raw.json         # Orchestrates Copy + Data Flow execution
└── publish_config.json            # ADF Git publish branch config
```

## Data model

The warehouse follows a classic **star schema**:

| Table | Type | Description |
|---|---|---|
| `Fact_Trips` | Fact | One row per trip: distance, fare, tip, total, revenue, duration, plus FKs to date/location/payment dimensions |
| `Dim_Date` | Dimension | Calendar attributes (year, quarter, month, day, week, hour) |
| `Dim_Location` | Dimension | Pickup/dropoff zone lookup (Borough, Zone, ServiceZone) |
| `Dim_Payment` | Dimension | Payment type lookup (Credit Card, Cash, No Charge, Dispute, Unknown, Voided Trip) |

## Data quality rules

The `df_raw_to_curated` data flow applies the following cleansing/filtering logic before data reaches the curated zone:

- Drops trips where `tpep_pickup_datetime > tpep_dropoff_datetime`
- Requires `passenger_count > 0` (nulls default to `1`)
- Bounds `trip_distance` to `[0, 19.5]` miles
- Bounds `fare_amount` to `[0, 72.3]`
- Bounds `total_amount` to `[0, 102.92]`
- Nulls in `Airport_fee`, `congestion_surcharge`, and `RatecodeID` are defaulted to `0`
- Adds derived columns: `Revenue` (`fare_amount + tip_amount`), `pickup_hour`, `trip_duration`

## Prerequisites

- An Azure subscription
- An **Azure Data Factory** instance with Git integration enabled, pointed at this repository (`adf_publish` branch is used for ARM template publishing — see `publish_config.json`)
- An **Azure Data Lake Storage Gen2** account with `raw` and `curated` containers
- An **Azure SQL Database** with `Dim_Date`, `Dim_Location`, `Dim_Payment`, and `Fact_Trips` tables created (schema above)
- Network/firewall rules allowing ADF's managed identity to reach ADLS and Azure SQL

## Deploying

1. In Azure Data Factory Studio, connect this repo as the factory's Git repository (or import the ARM template on the `adf_publish` branch).
2. Update the linked services (`ls_adls`, `ls_sql`) with your own storage account / SQL server details and credentials — the checked-in values are placeholders/encrypted references specific to the original environment.
3. In `ds_http_yellow_taxi.json`, update `relativeUrl` to point at the desired month of NYC TLC data (e.g. `trip-data/yellow_tripdata_2025-01.parquet`).
4. Publish the factory, then trigger `pl_web_to_raw` manually or on a schedule.

## Source data

Trip data is sourced from the [NYC Taxi & Limousine Commission (TLC) Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), served via CloudFront as monthly Parquet files.

## License

No license specified — add one if you intend for others to reuse this project.
