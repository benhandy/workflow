# Workflow

This repository contains personal projects where I explore data analysis, data science, and data engineering.

I mostly use AWS suite for cloud hosting and python/SQL for extract, transform, and load (ETL) processes.

I am deeply interested in all stages of the data lifecycle.

## Featured project: batch processing from an API

[![Open the notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/benhandy/workflow/blob/main/Batch_Data_Processing_from_an_API.ipynb)

The Spotify notebook demonstrates app-only authentication, paginated API requests, and batch processing across playlist and track data. It saves a timestamped JSON snapshot and compares direct `requests` calls with the Spotipy SDK.

### Run the notebook

1. Create a Spotify developer app and keep its client ID and secret private.
2. In Colab, add secrets named `CLIENT_ID` and `CLIENT_SECRET`. For local use, copy `.env.example` to `.env` and fill in those values.
3. Install the dependencies and open the notebook in Colab, Jupyter, or VS Code. Run the cells from the top.

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

The notebook makes live Spotify API requests. Endpoint availability and app access can change; check Spotify's current API documentation if a request is rejected. Do not commit `.env`, access tokens, or generated playlist exports.

### Technical choices

- Uses Spotify's client-credentials flow because the example reads public catalog data and does not need a user session.
- Keeps authentication, request handling, pagination, and batch extraction in separate functions so each part can be reused.
- Follows the API's pagination links for the batch pass; earlier cells also explore offset-based pagination.
- Writes a timestamped JSON snapshot for downstream processing. The notebook keeps the response in memory and is intended as a learning example, not a production ingestion service.
- Includes a Spotipy version as an SDK comparison alongside the direct HTTP implementation.

## Other work

The repository also contains notebooks and scripts exploring data quality, feature engineering, database comparison, and analytics.

**Tools and technologies:** Python, SQL, R, AWS Glue, RDS, S3, Athena, Firehose, Apache Airflow, Tableau, matplotlib, seaborn, Plotly, ggplot2, and gganimate.

[Older projects on DataCamp](https://www.datacamp.com/portfolio/benhandy)
