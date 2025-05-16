# Reference Hub
The "Datavault by Scalefree: Reference Hub" creates a reference Hub entity. Reference Hubs, unlike Standard Hubs which use a Hub Hashkey for data integration from multiple sources, are designed to store pre-standardized reference data, often from a single source like a staging table. This eliminates the need for a Hub Hashkey, allowing the Reference Hub to directly utilize the original reference key(s) and serve as a centralized repository for clean and consistent reference data.

***




To create a Reference Hub, simply right click on your DV Stage table, go to Add Node and select Reference Hub: 
![image](https://github.com/user-attachments/assets/86738d71-ed08-4cf5-a790-194450eebf7b)

The Reference Hub should contain only the reference keys and the technical attributes (LDTS, RSRC). No hash keys should be present in the Reference Hub.
![image](https://github.com/user-attachments/assets/98f00228-1906-4318-abab-3bcb1c6e347a)

On the Data Vault config panel, select the columns of your Reference Hub that represent the reference keys:
![image](https://github.com/user-attachments/assets/14f20102-c9e5-4259-a105-2903481c0095)

Now you can create and run your node. 

# Generated SQL code of Example

## Create Script
```sql
CREATE OR REPLACE TABLE "COALESCE_WORKSHOP"."CORE"."REF_HUB_NATION" (
  "N_NATIONKEY" NUMBER(38, 0) NOT NULL,
  "N_REGIONKEY" NUMBER(38, 0) NOT NULL,
  "LDTS" TIMESTAMP COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
  "RSRC" STRING COMMENT 'The Record Source (RSRC) describes the source of this data.'
  ) 
COMMENT = 'Nation data as defined by TPC-H'
```

## Run Script
```sql
INSERT INTO
  "COALESCE_WORKSHOP"."CORE"."REF_HUB_NATION"
WITH
  incoming AS (
    SELECT DISTINCT
      "DVSTG_NATION"."N_NATIONKEY" AS "N_NATIONKEY",
      "DVSTG_NATION"."N_REGIONKEY" AS "N_REGIONKEY",
      "DVSTG_NATION"."LDTS" AS "LDTS",
      "DVSTG_NATION"."RSRC" AS "RSRC"
    FROM
      "COALESCE_WORKSHOP"."CORE"."DVSTG_NATION" "DVSTG_NATION"
    WHERE
      "LDTS" > (
        SELECT
          COALESCE(
            MAX("LDTS"),
            TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS')
          )
        FROM
          "COALESCE_WORKSHOP"."CORE"."REF_HUB_NATION"
        WHERE
          "LDTS" != TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
      )
  ),
  distinct_target_ref_keys AS (
    SELECT
      N_NATIONKEY
    FROM
      "COALESCE_WORKSHOP"."CORE"."REF_HUB_NATION"
  ),
  new_records AS (
    SELECT
      "SRC".*
    FROM
      incoming "SRC"
    WHERE
      N_NATIONKEY NOT IN (
        SELECT
          N_NATIONKEY
        FROM
          distinct_target_ref_keys
      )
  )
SELECT
  *
FROM
  new_records
```