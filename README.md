# Azure-Project

# Incremental Data Pipeline with Azure Data Factory

An end-to-end incremental (CDC-style) data pipeline that copies tables from a SQL source into Azure Data Lake Storage Gen2, sends failure alerts by email, and prepares the data for transformation in Databricks.

## Architecture

```
SQL Database ──► Azure Data Factory ──► ADLS Gen2 (bronze) ──► Databricks (silver / gold)
                        │
                        └── on failure ──► Logic App ──► Gmail alert
```

## Tech Stack

- Azure Data Factory (orchestration)
- Azure SQL Database (source)
- Azure Data Lake Storage Gen2 (storage)
- Azure Logic Apps + Gmail connector (alerting)
- Azure Databricks / Delta Lake (transformation)

## How It Works

1. A **config list** (JSON) defines which tables to load:
   ```json
   [
     { "schema": "dbo", "table": "DimUser", "cdc_col": "updated_at", "from_date": "" }
   ]
   ```
2. A **ForEach** activity loops over every table in the list.
3. Inside the loop, for each table:
   - **Lookup** reads the last watermark from `bronze/<table>_cdc/cdc.json`.
   - **Copy** pulls only new or changed rows:
     ```sql
     select * from @{item().schema}.@{item().table}
     where @{item().cdc_col} > '@{if(empty(item().from_date), activity('last_cdc').output.firstRow.cdc, item().from_date)}'
     ```
   - **Lookup/Script** gets `max(cdc_col)` from the source table.
   - **Copy/Script** writes the new watermark back to `cdc.json`.
4. On failure, a **Web activity** calls the Logic App, which emails the team.

## Repository Structure

```
.
├── pipeline/        # ADF pipeline JSON
├── dataset/         # ADF datasets
├── linkedService/   # Linked services (no secrets)
├── trigger/         # Schedule triggers
├── config/          # Table list / watermark config
├── logic-app/       # Logic App workflow definition
├── databricks/      # Notebooks (silver/gold)
└── README.md
```

## Setup

### Prerequisites
- Azure subscription
- ADF, ADLS Gen2 (container `bronze`), SQL Database, Logic App, Databricks workspace
- Gmail account authorized in the Logic App connection

### Steps
1. Create the linked services (SQL, ADLS Gen2) and datasets.
2. Seed the watermark file for each table, e.g. `bronze/DimUser_cdc/cdc.json`:
   ```json
   {"cdc": "1900-01-01"}
   ```
3. Import the pipeline JSON and publish.
4. Deploy the Logic App and paste its HTTP POST URL into the pipeline's alert Web activity.
5. Add a schedule trigger.

## Alerting

The Web activity sends this body to the Logic App:

```json
{
  "Pipeline_name": "@{pipeline().Pipeline}",
  "Pipeline_runID": "@{pipeline().RunId}"
}
```

The Logic App emails the pipeline name and run ID to the team.

## Lessons Learned

- `item()` only works inside a ForEach, not in datasets. Pass values through dataset parameters.
- Watch for stray spaces in path expressions (`_cdc /cdc.json`).
- Each table's `cdc_col` must exist in that table.
- Gmail connections need all OAuth scopes granted, or you get a 403.

## Future Improvements

- Merge CDC data into Delta tables in Databricks (silver/gold)
- Add Get Metadata checks for first-run handling
- Parameterize environments (dev/prod) with CI/CD

## Author

Siyaram · [LinkedIn](https://www.linkedin.com/in/siyaram123/)

<img width="1912" height="814" alt="image" src="https://github.com/user-attachments/assets/e4d83443-20fc-4185-bee0-4abe47c76d3c" />

<img width="1914" height="909" alt="image" src="https://github.com/user-attachments/assets/4badbb30-42b0-4300-9a7c-ea6ecdbd79ef" />

<img width="1915" height="661" alt="image" src="https://github.com/user-attachments/assets/99d83fd3-7e46-4998-ae2d-8bf96ab0a041" />
<img width="1920" height="972" alt="image" src="https://github.com/user-attachments/assets/853af5ee-ba17-49ab-b89c-5cd8e051793c" />


<img width="1919" height="903" alt="image" src="https://github.com/user-attachments/assets/998c332d-5d94-4ce1-97c7-a164a2b97daa" />
<img width="1917" height="709" alt="image" src="https://github.com/user-attachments/assets/cebc7d2d-e52d-4bd4-b0c5-98977e8aefa4" />

<img width="1920" height="890" alt="image" src="https://github.com/user-attachments/assets/9086bcb4-2063-4062-8ec4-f7b94e2ae07a" />
<img width="1920" height="939" alt="image" src="https://github.com/user-attachments/assets/6602bb95-2be7-4d06-ac7a-1f28833a1940" />

<img width="1918" height="939" alt="image" src="https://github.com/user-attachments/assets/d3af86dc-9f49-4996-a92a-1df53a04af08" />
<img width="1920" height="970" alt="image" src="https://github.com/user-attachments/assets/bc4db932-14a9-481b-8ef4-a2f2b08a0729" />

<img width="1910" height="891" alt="image" src="https://github.com/user-attachments/assets/7d4f5381-beaa-4559-823e-ff2f9dc7b8a9" />


<img width="1909" height="1051" alt="image" src="https://github.com/user-attachments/assets/fed47f30-1b80-499a-b226-365e36315fbb" />
<img width="1915" height="966" alt="image" src="https://github.com/user-attachments/assets/eb05c1f0-b344-4564-81de-cf4390269b95" />
<img width="1918" height="975" alt="image" src="https://github.com/user-attachments/assets/eadee6aa-8d21-42d5-9565-c9b7e987fd0a" />

<img width="1912" height="973" alt="image" src="https://github.com/user-attachments/assets/031c195c-eeca-4bcb-8041-56120d934535" />
<img width="1917" height="982" alt="image" src="https://github.com/user-attachments/assets/d9445001-dee1-495a-a4c9-64965251c109" />

<img width="1919" height="977" alt="image" src="https://github.com/user-attachments/assets/35a35396-227b-48a5-a037-b0bca9d89541" />
<img width="1920" height="971" alt="image" src="https://github.com/user-attachments/assets/1761a814-1fe2-464f-bdc7-fa0612d295bd" />
<img width="1920" height="978" alt="image" src="https://github.com/user-attachments/assets/0fea6907-eb7f-4cb6-b088-16ce580b37e0" />
<img width="1916" height="986" alt="image" src="https://github.com/user-attachments/assets/86b1f1a4-3182-44de-8195-c115378cc83c" />
<img width="1920" height="968" alt="image" src="https://github.com/user-attachments/assets/62f2c6e0-7269-4931-b38a-02cfa005cca6" />
<img width="1913" height="957" alt="image" src="https://github.com/user-attachments/assets/017dd1b9-d776-4541-b722-07c9117cb6b4" />

<img width="1920" height="970" alt="image" src="https://github.com/user-attachments/assets/fcefce38-57bc-4a6b-9881-6a01c3e825c4" />
<img width="1918" height="977" alt="image" src="https://github.com/user-attachments/assets/0aa02ca5-f3f1-433d-a6d0-0314790ffe40" />
select * from @{pipeline().parameters.schema}.@{pipeline().parameters.table} where @{pipeline().parameters.cdc_col}>'@{activity('last_ctc').output.value[0].cdc}'
## back filling data
select * from @{pipeline().parameters.schema}.@{pipeline().parameters.table} where @{pipeline().parameters.cdc_col}> '@{if(empty(pipeline().parameters.from_date),activity('last_ctc').output.value[0].cdc,pipeline().parameters.from_date)}'

## before loop
<img width="1918" height="983" alt="image" src="https://github.com/user-attachments/assets/77edd6c7-0de5-422a-a3a6-5c3ebc00faa6" />
pipeline running
<img width="1920" height="981" alt="image" src="https://github.com/user-attachments/assets/004a5d0e-7440-4555-99db-b84fbfce6bef" />

loop result
<img width="1920" height="973" alt="image" src="https://github.com/user-attachments/assets/e4ba658a-8f87-4840-9c32-5302c7db5511" />
<img width="1920" height="977" alt="image" src="https://github.com/user-attachments/assets/4e5d0f3c-1e48-4b15-8a0f-a489c11644ee" />
pipeline fail for some tables as updated_at column is not available.
<img width="1914" height="973" alt="image" src="https://github.com/user-attachments/assets/963fedcf-803d-4e24-8b99-bac3417018af" 

  after correct column name

  <img width="1917" height="971" alt="image" src="https://github.com/user-attachments/assets/03025414-c114-4b81-832c-8eb3fa7d8741" />
<img width="1920" height="985" alt="image" src="https://github.com/user-attachments/assets/8ac28a3e-f0e3-4569-9fc2-9ce1a1fbbafb" />
<img width="1920" height="972" alt="image" src="https://github.com/user-attachments/assets/ad835403-203c-4a19-9396-4143b4e18f06" />
<img width="1916" height="970" alt="image" src="https://github.com/user-attachments/assets/ec441e24-09d0-45de-9325-8198f2e2e164" />
<img width="1920" height="978" alt="image" src="https://github.com/user-attachments/assets/7ffd4b9c-4ad6-40af-ab80-dddebf11984a" />
Pipeline failed and success Alert mailes by Logic app

<img width="1920" height="973" alt="image" src="https://github.com/user-attachments/assets/54de610b-a3d0-4532-8551-75d216de51dc" />
<img width="1915" height="973" alt="image" src="https://github.com/user-attachments/assets/b46b89f2-d8e0-4a39-adb1-5f73e614eb41" />
<img width="1920" height="979" alt="image" src="https://github.com/user-attachments/assets/ed6b68fc-0223-4601-839a-19d913c14259" />

<img width="1914" height="972" alt="image" src="https://github.com/user-attachments/assets/b684ac28-f0cd-41c8-8c7d-825fb3e46870" />

<img width="1911" height="971" alt="image" src="https://github.com/user-attachments/assets/9b479abc-f971-46d9-9586-aaf8dd88c116" />

<img width="1917" height="966" alt="image" src="https://github.com/user-attachments/assets/ea5cc67f-ac0f-40bd-89bb-2b82cf783be1" />
<img width="1920" height="972" alt="image" src="https://github.com/user-attachments/assets/7a860f4f-3efd-4544-8cc6-ad2507df11e8" />
<img width="1920" height="976" alt="image" src="https://github.com/user-attachments/assets/9ea83f99-6f60-4366-8f34-7150a8e18445" />
<img width="1917" height="976" alt="image" src="https://github.com/user-attachments/assets/94723ab6-83cf-4d41-8700-4ac25cc53ef8" />

