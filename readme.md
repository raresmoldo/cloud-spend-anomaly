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
```

`make generate` rulează:

```bash
PYTHONPATH=src python -m generator.generate_telemetry \
  --seed 42 --days 60 --end-date 2026-11-30 --out data/raw --clean
```

După instalarea pachetului, scriptul de consolă `generate-telemetry` acceptă
aceleași flag-uri. PySpark și Delta Lake **nu** sunt necesare pentru generare sau
teste; sunt trecute la extra-ul opțional `spark` pentru job-urile următoare.

## Date generate

```text
data/raw/                                 # generate, ignorate de git
├── manifest.json                         # ground truth: numărări, ferestre, etichete
├── job_runs/
│   └── dt=YYYY-MM-DD/job_runs.jsonl      # 60 de fișiere; rulări valide + 1 linie coruptă/zi
└── table_health/
    └── dt=YYYY-MM-DD/table_health.jsonl  # 60 de fișiere; snapshot-uri zilnice
```

Cu argumentele implicite (seed 42, 60 de zile până la 2026-11-30), rularea scrie
510 `job_runs` valide, 60 de linii brute corupte și 420 de rânduri în `table_health`.

Anomalii injectate (offset-uri de zile indexate de la 0 față de `start_date`; datele implicite în
paranteze):

| Anomalie | Fereastră | Ce se modifică |
| --- | --- | --- |
| Small-file bloat | zilele 33-37 (2026-11-04 până la 2026-11-08) | Snapshot-uri `silver.job_runs`: `file_count` 400-1200 și `avg_file_size_mb` 0.8-5.0 MB |
| Data skew / shuffle spike | zilele 20-22 (2026-10-22 până la 2026-10-24) | `transform_orders` și `build_revenue_marts`: `shuffle_read_mb` de 15-25x față de baseline |
| Retry storm / runaway runtime | zilele 47-50 (2026-11-18 până la 2026-11-21) | Slotul 01:30 pentru `feature_store_refresh` este înlocuit cu 8-10 încercări în lanț; runtime-ul și costul cresc, rândurile scrise rămân constante |
| Rânduri malformed / corupte | în fiecare zi | 1 linie brută în plus/zi: `run_id` null, durată negativă, status invalid sau JSON invalid |

Vezi [`docs/generator.md`](docs/generator.md) pentru modelul exact și formatul manifestului,
iar [`docs/data_dictionary.md`](docs/data_dictionary.md) pentru scheme și reguli de validare.

## Structura repository-ului

```text
.github/workflows/ci.yml     # Ruff + pytest pe Python 3.11 și 3.12
infra/                       # stub-uri Terraform (ilustrative, neaplicate)
src/
├── common/                  # schemas.py, validation.py
├── generator/               # profiles.py, baseline.py, anomalies.py, generate_telemetry.py
├── jobs/                    # stub-uri job-uri PySpark: ingest_raw.py, detect_anomalies.py
└── sql/                     # placeholder-e pentru DDL și verificări de anomalii
tests/                       # conftest.py, test_generator.py
docs/                        # architecture.md, data_dictionary.md, generator.md
data/                        # data/README.md; data/raw/ este generat și ignorat
pyproject.toml, Makefile, .gitignore
```

## Alegeri de design și presupuneri

- **Delta Lake** este formatul deschis de tabele ales (extra-ul `spark` include
  `pyspark` 3.5.x și `delta-spark` 3.2.x). Generatorul scrie doar JSONL, deci
  nu este nevoie de Spark/JVM astăzi. Apache Iceberg ar avea nevoie de configurarea unui catalog
  fără beneficii în acest stadiu.
- **Formatul brut este JSONL**, partiționat Hive după data UTC. Rândurile corupte rămân în
  fluxul brut ca un job ulterior de ingestie să le poată carantina; generatorul nu
  le pre-carantinează. `quarantine_records` este produs prin validare.
- **Toate timestamp-urile sunt UTC** și serializate ca `YYYY-MM-DDTHH:MM:SSZ`.
- **Data ancoră implicită este fixă** (`2026-11-30`), astfel încât output-ul implicit să fie
  reproductibil în timp; transmite `--end-date` pentru a muta fereastra.
- **Costul este derivat**: `compute_units * unit_rate_usd`; nu este un câmp stocat
  în `job_runs`. `compute_units` urmărește la rândul său runtime-ul.
- Datele generate sunt ignorate de git, dar reproductibile din seed. Terraform, SQL
  și job-urile Spark sunt deliberat stub-uri în acest milestone.