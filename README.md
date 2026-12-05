# SEC_EDGAR

Personal sandbox for working with [SEC EDGAR](https://www.sec.gov/edgar) company-facts (XBRL) data stored in AWS S3.

> **Status:** the `main` branch is only the starting point. It contains a small S3 helper module and a placeholder entry point. The actual pipeline work (medallion layers with PySpark, KPI tables and a Streamlit dashboard) lives on the [`dev`](../../tree/dev) branch and has its own README there.

## What is on `main`

- `utils/aws_utils.py` - boto3 helpers:
  - `get_s3_client()` returns an S3 client using the standard AWS credential chain.
  - `get_files(bucket_name, prefix)` pages through `list_objects_v2` and prints each key.
  - `get_file(bucket_name, key)` reads an object and returns it decoded as UTF-8.
- `main.py` - empty placeholder.

## Tech stack

| Area | Tool |
|---|---|
| Language | Python >= 3.12 |
| Packaging | uv (`pyproject.toml`, `uv.lock`) |
| Cloud storage | AWS S3 via `boto3` / `botocore[crt]` |
| HTTP | `requests` (declared; not yet used on `main`) |
| Config | `python-dotenv` (declared; not yet used on `main`) |

## Project structure

```
.
├── main.py              # placeholder
├── utils/aws_utils.py   # S3 list/read helpers
├── pyproject.toml
└── uv.lock
```

## Setup and run

```bash
uv sync
```

AWS credentials must be available through the usual mechanisms (environment variables, shared credentials file, or a profile). Then import the helpers:

```python
from utils.aws_utils import get_file
text = get_file(bucket_name="<your-bucket>", key="raw/companyfacts/CIK0000320193.json")
```

Running `python utils/aws_utils.py` executes the `__main__` block, which reads a sample object from a hard-coded bucket and key; edit those values to your own bucket first.

## Known limitations

- No EDGAR API client, tests or CI on `main`.
- The bucket name is hard-coded in the `__main__` block of `utils/aws_utils.py`.
- EDGAR requests require a descriptive `User-Agent` header; set one when adding a client.
- For the full pipeline and dashboard, see the `dev` branch.
