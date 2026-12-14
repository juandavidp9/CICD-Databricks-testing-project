# Databricks Declarative Automation Bundles – CI/CD Project

This repository contains a Citi Bike ETL project built with **Databricks Declarative Automation Bundles**, Python/PySpark, Unity Catalog, and GitHub Actions. It supports three environments: **DEV**, **TEST**, and **PROD**.

The project has been tested on **AWS Databricks Premium workspaces using Serverless compute**.

## Environments

Each environment has its own Databricks workspace and catalog:

| Environment | Bundle target | Catalog |
|---|---|---|
| DEV | `dev` | `dev` |
| TEST | `test` | `test` |
| PROD | `prod` | `prod` |

Update the workspace URLs in `databricks.yml` before deploying. The three workspaces should be attached to the same Unity Catalog metastore if you want to manage the three catalogs from that metastore.

## Unity Catalog setup

Create the schemas and managed volume manually in each catalog before the first deployment. Run the following SQL in each environment, replacing `dev` with `test` or `prod` as appropriate:

```sql
CREATE SCHEMA IF NOT EXISTS dev.`00_landing`;
CREATE SCHEMA IF NOT EXISTS dev.`01_bronze`;
CREATE SCHEMA IF NOT EXISTS dev.`02_silver`;
CREATE SCHEMA IF NOT EXISTS dev.`03_gold`;

CREATE VOLUME IF NOT EXISTS
  dev.`00_landing`.source_citibike_data;
```

Upload `data/sample/JC-202503-citibike-tripdata.csv` to the volume in each catalog:

```text
/Volumes/dev/00_landing/source_citibike_data/JC-202503-citibike-tripdata.csv
/Volumes/test/00_landing/source_citibike_data/JC-202503-citibike-tripdata.csv
/Volumes/prod/00_landing/source_citibike_data/JC-202503-citibike-tripdata.csv
```

Upload the file through **Catalog Explorer → catalog → 00_landing → source_citibike_data**. Catalogs, schemas, volumes, and the CSV are prerequisites; the current bundle deployment does not create or copy them.

## Service Principals and permissions

Use separate Databricks-managed Service Principals for the automated TEST and PROD deployments:

| Environment | Identity |
|---|---|
| DEV | Your Databricks user for local development |
| TEST | `github-actions-test` |
| PROD | `github-actions-prod` |

Assign each Service Principal to its matching workspace and generate an OAuth M2M secret. For this Serverless project, grant the **Workspace access** entitlement and write/manage access only to the bundle deployment folder configured by `root_path`. Do not grant workspace-admin or Databricks SQL access unless another workload requires it.

### Unity Catalog grants for Jobs (notebooks and Python scripts)

The current Jobs read the source CSV, then create or overwrite tables in the Bronze, Silver, and Gold schemas. For each environment, grant its Service Principal the following privileges on its own catalog. Replace `dev` and `<SP-APPLICATION-ID>` with the relevant catalog and Service Principal application ID:

```sql
GRANT USE CATALOG ON CATALOG dev TO `<SP-APPLICATION-ID>`;

GRANT USE SCHEMA ON SCHEMA dev.`00_landing` TO `<SP-APPLICATION-ID>`;
GRANT READ VOLUME ON VOLUME dev.`00_landing`.source_citibike_data TO `<SP-APPLICATION-ID>`;

GRANT USE SCHEMA ON SCHEMA dev.`01_bronze` TO `<SP-APPLICATION-ID>`;
GRANT CREATE TABLE ON SCHEMA dev.`01_bronze` TO `<SP-APPLICATION-ID>`;

GRANT USE SCHEMA ON SCHEMA dev.`02_silver` TO `<SP-APPLICATION-ID>`;
GRANT CREATE TABLE ON SCHEMA dev.`02_silver` TO `<SP-APPLICATION-ID>`;

GRANT USE SCHEMA ON SCHEMA dev.`03_gold` TO `<SP-APPLICATION-ID>`;
GRANT CREATE TABLE ON SCHEMA dev.`03_gold` TO `<SP-APPLICATION-ID>`;
```

No separate `run_as` is configured, so Databricks uses the job creator as its Run as identity. The same Service Principal therefore deploys and runs the Jobs. It should own the tables it creates; ownership gives it access for later tasks and repeated runs. If tables already exist under another owner, transfer ownership to this Service Principal. Otherwise, normal overwrites need `SELECT` and `MODIFY`; replacing a table/schema can require table ownership or `MANAGE` plus `CREATE TABLE`. Do not grant `ALL PRIVILEGES` on the catalog.

### Additional grants for the Lakeflow pipeline

The Lakeflow pipeline resource currently sets `schema: default` in `resources/citibike_etl_pipeline.Lakeflow pipeline.yml`. Therefore, its four pipeline tables are published in `<catalog>.default`, not in the separate Bronze/Silver/Gold schemas. If you deploy or run the Lakeflow pipeline pipeline, make sure the `default` schema exists and add:

```sql
GRANT USE SCHEMA ON SCHEMA dev.default TO `<SP-APPLICATION-ID>`;
GRANT CREATE TABLE ON SCHEMA dev.default TO `<SP-APPLICATION-ID>`;
```

The Lakeflow pipeline run-as identity defaults to the pipeline creator, so use the same Service Principal. It also needs `USE CATALOG`, `USE SCHEMA` on `00_landing`, and `READ VOLUME` as shown above. These Lakeflow pipeline-specific grants are not needed when deploying only the Jobs.

## GitHub Actions

This repository currently implements CI/CD with GitHub Actions. Create the GitHub Environments **`test`** and **`prod`** under **Settings → Environments**. The `dev` target is used for local development and is not currently a CD stage.

Add these environment secrets to both `test` and `prod`, using values from the corresponding workspace and Service Principal:

| Secret | Value |
|---|---|
| `DATABRICKS_HOST` | Workspace URL |
| `DATABRICKS_CLIENT_ID` | Service Principal application ID |
| `DATABRICKS_CLIENT_SECRET` | OAuth M2M secret |

Keep the values separate between environments. Configure a required reviewer or another protection rule for `prod`. The workflow deploys to TEST first and proceeds to PROD only after TEST succeeds and the production approval is granted. Do not commit credentials to Git.

## Local setup and deployment

Install Python 3.11 dependencies in separate environments:

```bash
python3.11 -m venv .venv_dbc
source .venv_dbc/bin/activate
pip install -r requirements-dbc.txt
```

```bash
python3.11 -m venv .venv_pyspark
source .venv_pyspark/bin/activate
pip install -r requirements-pyspark.txt
```

Install the Databricks CLI:

```bash
curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
```

Validate and deploy a target using an authenticated Databricks CLI profile:

```bash
databricks bundle validate --target dev
databricks bundle deploy --target dev
```

Use `--target test` or `--target prod` when deploying those environments. In normal operation, GitHub Actions handles TEST and PROD deployments.

## References

- [Databricks Declarative Automation Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/)
- [Unity Catalog privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/access-control/privileges-reference)
- [Unity Catalog volume privileges](https://docs.databricks.com/aws/en/volumes/privileges)
- [Jobs run-as identity](https://docs.databricks.com/aws/en/jobs/privileges)
- [Lakeflow pipeline permissions](https://docs.databricks.com/aws/en/ldp/privileges)
- [GitHub Actions environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
