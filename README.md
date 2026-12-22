# cloud-spend-anomaly

Telemetrie sintetică de costuri cloud plus scheletul pentru un lakehouse **Delta Lake**
care va detecta anomalii de cost și de sănătate a tabelelor.

Numele proiectului este `cloud-spend-anomaly`; arhitectura de stocare/tabele este un
open lakehouse (Delta Lake, cu fișiere Parquet, un transaction log și Spark SQL).

## Ce este implementat în acest milestone

- **Generator sintetic determinist** (`src/generator/`) care produce 60 de zile
  de rulări baseline de pipeline și snapshot-uri de sănătate a tabelelor, cu anomalii injectate cu seed.
- **Scheme explicite** (`src/common/schemas.py`) pentru `job_runs`, `table_health`
  și `quarantine_records`.
- **Funcții pure de validare/carantinare** (`src/common/validation.py`) partajate de
  teste și de job-urile viitoare.
- **Teste** (`tests/test_generator.py`), configurație Ruff, Makefile, GitHub
  Actions CI și documentație.
- **Stub-uri** pentru job-uri PySpark (`src/jobs/`), DDL/verificări SQL (`src/sql/`) și
  Terraform (`infra/terraform/`). Acestea nu sunt încă funcționale în mod intenționat.

## Quickstart

Necesită Python 3.11+ (CI rulează 3.11 și 3.12). Generatorul și testele sale folosesc
doar biblioteca standard, pytest și Ruff.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[dev]"

make generate   # scrie în data/raw/ (60 de zile, seed 42, data de final 2026-11-30)
make test
make lint
