# dbt Tutorial — NYC Parking Violations

A dbt (data build tool) project using DuckDB as the database backend, with NYC parking violation data as the source.

---

## Project Structure

```
dbt-tutorial/
├── data/
│   ├── ParkingViolationCodes_Nov_2018.csv   # source data
│   ├── ParkingViolationCodes_Nov_2018.xlsx  # source data (Excel)
│   ├── OpenDataPortalMonthlyIssuance20160920.xlsx
│   └── nyc_parking_violations.db           # DuckDB database file (generated)
├── nyc_parking_violations/                  # dbt project root
│   ├── dbt_project.yml                      # project config
│   ├── profiles.yml                         # connection profiles
│   ├── models/
│   │   └── first_model.sql                  # example SQL model
│   ├── analyses/
│   ├── macros/
│   ├── seeds/
│   ├── snapshots/
│   ├── tests/
│   └── target/                              # compiled output (auto-generated)
├── run_sql.ipynb                            # Jupyter notebook for ad-hoc queries
├── requirements.txt                         # Python dependencies
└── SETUP.md                                 # this file
```

---

## Prerequisites

### 1. Python

- **Version:** Python 3.8 or higher
- **Download:** https://www.python.org/downloads/
- Verify: `python --version`

### 2. pip

Included with Python 3.4+. Verify: `pip --version`

### 3. (Recommended) Virtual Environment

Using a virtual environment keeps dependencies isolated.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows PowerShell
# or
.\.venv\Scripts\activate.bat   # Windows CMD
# or
source .venv/bin/activate      # macOS / Linux
```

### 4. Jupyter (for the notebook)

Included via VS Code's Jupyter extension, or install manually:

```powershell
pip install notebook
```

---

## Installation

From the **repository root** (`c:\projects\dbt-tutorial`):

```powershell
pip install -r requirements.txt
```

This installs:

| Package | Version | Purpose |
|---|---|---|
| `dbt-core` | 1.6.1 | dbt runtime |
| `dbt-duckdb` | 1.6.0 | dbt adapter for DuckDB |
| `duckdb` | 0.9.0 | embedded analytical database |
| `requests` | >=2.28 | HTTP library (dbt dependency) |

Verify dbt installed correctly:

```powershell
dbt --version
```

---

## Database Setup (One-Time)

The DuckDB database (`data/nyc_parking_violations.db`) must be seeded with the source CSV before running dbt models.

### Option A — via Jupyter Notebook

1. Open `run_sql.ipynb` in VS Code (or JupyterLab).
2. Run the cell that creates the `PARKING_VOILATION_CODES` table:

```python
sql_query_import_violations = '''CREATE OR REPLACE TABLE PARKING_VOILATION_CODES AS
SELECT * FROM read_csv_auto('data/ParkingViolationCodes_Nov_2018.csv', header=True)'''

with duckdb.connect("data/nyc_parking_violations.db") as con:
    con.sql(sql_query_import_violations)
```

> **Note:** Run cells top-to-bottom. The kernel crash shown in the notebook history was caused by running a `SELECT` before the table existed — safe to ignore once the import cell has been run.

### Option B — via Python script

```powershell
python -c "
import duckdb
with duckdb.connect('data/nyc_parking_violations.db') as con:
    con.sql(\"\"\"CREATE OR REPLACE TABLE PARKING_VOILATION_CODES AS
    SELECT * FROM read_csv_auto('data/ParkingViolationCodes_Nov_2018.csv', header=True)\"\"\")
print('Table created successfully.')
"
```

### Verify the data loaded

```powershell
python -c "
import duckdb
with duckdb.connect('data/nyc_parking_violations.db') as con:
    print(con.sql('SELECT * FROM PARKING_VOILATION_CODES LIMIT 5').df())
"
```

---

## Running dbt

All `dbt` commands must be run from inside the **dbt project directory**:

```powershell
cd nyc_parking_violations
```

### Connection Profile

The project uses `profiles.yml` (already committed at `nyc_parking_violations/profiles.yml`):

```yaml
nyc_parking_violations:
  outputs:
    dev:
      type: duckdb
      path: '../data/nyc_parking_violations.db'   # relative to project dir
    prod:
      type: duckdb
      path: './data/prod_nyc_parking_violations.db'
  target: dev
```

> dbt normally reads `profiles.yml` from `~/.dbt/profiles.yml`. Because this project commits the profile inside the project directory, dbt finds it automatically when run from within `nyc_parking_violations/`.

### Core Commands

```powershell
# Compile all models (generates SQL in target/compiled/) without executing
dbt compile

# Run all models against the dev DuckDB database
dbt run

# Run a specific model
dbt run --select first_model

# Run tests defined in the tests/ directory
dbt test

# Run models then immediately test them
dbt build

# Remove compiled and run artifacts
dbt clean

# Show the dependency graph
dbt ls
```

### Targeting prod

```powershell
dbt run --target prod
```

---

## Debugging

### 1. Check dbt logs

Logs are written to two locations:

- `nyc_parking_violations/logs/dbt.log` — dbt project log
- `logs/dbt.log` — root-level log

```powershell
# Tail the latest log (PowerShell)
Get-Content nyc_parking_violations\logs\dbt.log -Tail 50
```

### 2. Verbose output

```powershell
dbt run --debug
```

### 3. Inspect compiled SQL

After `dbt compile` or `dbt run`, the compiled (rendered) SQL is written to:

```
nyc_parking_violations/target/compiled/nyc_parking_violations/models/<model_name>.sql
```

The actually-executed SQL (with `CREATE TABLE / VIEW` wrappers) is at:

```
nyc_parking_violations/target/run/nyc_parking_violations/models/<model_name>.sql
```

### 4. Connect directly to DuckDB for ad-hoc queries

```powershell
# Interactive DuckDB shell (if duckdb CLI is installed separately)
duckdb data/nyc_parking_violations.db

# Or via Python
python -c "
import duckdb
with duckdb.connect('data/nyc_parking_violations.db') as con:
    con.sql('SHOW TABLES').show()
"
```

### 5. Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `Database not found` | DuckDB file missing | Run the database setup step above |
| `Table PARKING_VOILATION_CODES does not exist` | Source table not seeded | Run Option A or B in **Database Setup** |
| `Could not find profile named 'nyc_parking_violations'` | Running dbt from wrong directory | `cd nyc_parking_violations` first |
| `dbt: command not found` | dbt not installed or venv not active | Activate venv, then `pip install -r requirements.txt` |
| `pip install` fails on `duckdb` | C++ build tools missing on Windows | Install [Visual C++ Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/) |

---

## Ad-Hoc Queries (Jupyter Notebook)

Open `run_sql.ipynb` from the **repo root** (so that relative paths like `data/nyc_parking_violations.db` resolve correctly).

Make sure the Jupyter kernel is using the same Python environment where `duckdb` was installed:

1. In VS Code: `Ctrl+Shift+P` → **Jupyter: Select Interpreter to Start Jupyter Server** → choose `.venv`.
2. In the notebook, select the `.venv` kernel from the top-right kernel picker.

---

## Quick Start (End-to-End)

```powershell
# 1. Clone / navigate to repo
cd c:\projects\dbt-tutorial

# 2. Create and activate virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt

# 4. Seed the database from CSV
python -c "
import duckdb
with duckdb.connect('data/nyc_parking_violations.db') as con:
    con.sql(\"\"\"CREATE OR REPLACE TABLE PARKING_VOILATION_CODES AS
    SELECT * FROM read_csv_auto('data/ParkingViolationCodes_Nov_2018.csv', header=True)\"\"\")
print('Done.')
"

# 5. Enter the dbt project and run
cd nyc_parking_violations
dbt run

# 6. Verify
dbt test
```

---

## Key File Reference

| File | Purpose |
|---|---|
| [requirements.txt](requirements.txt) | Python package versions |
| [nyc_parking_violations/dbt_project.yml](nyc_parking_violations/dbt_project.yml) | dbt project settings, model materialization config |
| [nyc_parking_violations/profiles.yml](nyc_parking_violations/profiles.yml) | Database connection config (dev/prod) |
| [nyc_parking_violations/models/first_model.sql](nyc_parking_violations/models/first_model.sql) | Example dbt SQL model |
| [data/ParkingViolationCodes_Nov_2018.csv](data/ParkingViolationCodes_Nov_2018.csv) | Raw source data |
| [data/nyc_parking_violations.db](data/nyc_parking_violations.db) | DuckDB database file (generated) |
| [run_sql.ipynb](run_sql.ipynb) | Jupyter notebook for ad-hoc DuckDB queries |
