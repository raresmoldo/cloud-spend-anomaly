# Cloud & Compute Spend Anomaly Detector

Un proiect de portofoliu pentru inginerie a datelor orientat spre detectarea anomaliilor de cost și performanță în pipeline-uri de date.

> **Status curent:** Etapa 1 (scheletul repository-ului, contractele de date și generatorul sintetic de telemetrie).

## Ce include această etapă
- **Structură de proiect modulară:** directoare dedicate pentru infrastructură (`infra/`), generator (`src/generator/`), job-uri PySpark (`src/jobs/`), query-uri SQL (`src/sql/`), teste (`tests/`), documentație (`docs/`) și CI (`.github/workflows/`).
- **Scheme explicite de date:**
  - `job_runs` — metadate de execuție (`run_id`, `pipeline_name`, `environment`, `started_at`, `ended_at`, `duration_sec`, `compute_units`, `unit_rate_usd`, `rows_read`, `rows_written`, `shuffle_read_mb`, `status`, `ingested_at`).
  - `table_health` — snapshot-uri zilnice de stocare (`snapshot_date`, `table_name`, `partition_key`, `file_count`, `total_size_mb`, `avg_file_size_mb`).
  - `quarantine_records` — structură pentru înregistrări invalide (`raw_payload`, `rejection_reason`, `rejected_at`).
- **Generator sintetic determinist (`src/generator/generate_telemetry.py`):** produce 60 de zile de execuții normale plus anomalii injectate controlat:
  - *small-file bloat* (`avg_file_size_mb < 8`, număr mare de fișiere),
  - *data skew / shuffle spike* (`shuffle_read_mb` de 15–25x peste baseline),
  - *retry storms* și durate anormal de mari la același volum de `rows_written`,
  - rânduri corupte (durată negativă, `run_id` lipsă, status invalid).
- **Teste automate (`tests/test_generator.py`):** verifică datele generate local în `data/raw/`.

## Structura repository-ului
- `infra/` — stub-uri Terraform pentru resursele viitoare din Azure
- `src/generator/` — generatorul de telemetrie sintetică cu seed fix
- `src/jobs/` — rezervat pentru pipeline-urile PySpark (etapele următoare)
- `src/sql/` — rezervat pentru modelele SQL (etapele următoare)
- `tests/` — teste `pytest`
- `docs/` — documentație și note tehnice
- `.github/workflows/` — pregătit pentru CI

## Pași următori
- Implementarea ingestiei **Bronze → Silver** în PySpark cu deduplicare și carantinare (`quarantine`).
- Compaction / maintenance și benchmark înainte vs. după.
- Modele SQL (**Gold**) pentru detectarea anomaliilor de cost și a tabelelor candidate pentru compactare.
