The "Datavault4Coalesce: Record Tracking Satellite" node creates a record tracking satellite entity, tracking the appearences of a Hub or Link hashkey.




## User Configuration
<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Hashkey Column</td>
<td>string</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a column selector 'Hashkey Column'. Select the hashkey inside this RTS that you want to track.
</td>
</tr>
</table>

## System Columns

No Sys Columns are added inside a Record Tracking Satellite Node.

<h1>Example</h1>

In this example the Record Tracking Satellite 'RTS_CUSTOMER' is being created. The source table is 'DVSTG_CUSTOMER'. 
<br/><br/>
<img width="528" alt="RTS_CUSTOMER_Highlighted" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/4214a763-78ef-4a4c-9d1d-d9ff9bff0bd7">

<b>Create the Stage Node: </b>

Create multiple Hash Columns, by selecting the following columns, and per selection, do 'right-click'->'Generate Hash Column'. Rename the output accordingly.
- **HK_CUSTOMER_H**: 
    - C_CUSTKEY
- **HK_NATION_H**:
    - C_NATIONKEY
- **HK_CUSTOMER_NATION_L**:
    - C_CUSTKEY
    - C_NATIONKEY

This is how your Stage Node should look like (not all columns are shown):
<br/><br/>
<img width="920" alt="DVSTG_CUSTOMER_cols" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/08c84400-785a-4a26-bf34-edb86132b8b2">

<b>Create the node:</b>

* Within your Node *DVSTG_CUSTOMER*, multi-select the following columns:
  * HK_CUSTOMER_H
  * LDTS
  * RSRC
* Then do 'right-click' -> 'Add Node' -> 'Datavault by Scalefree: Record Tracking Satellite'
* Rearrange the columns in the new Node, so that the Customer Hashkey is at the top, followed by LDTS and RSRC: 
<br/><br/>

<img width="920" alt="RTS_CUSTOMER_cols" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/1dbbaaf6-3915-4509-b466-da3ae70ff551">

<br/><br/>


* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector 'Hashkey Column'
  * Select the hashkey that you want to track, *HK_CUSTOMER_H*.
<br/><br/>

<img width="668" alt="RTS_CUSTOMER_config" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/978d815e-4d85-4dda-a566-06ec198ad225">

<br/><br/>
* Create and run the node 
<br/><br/>


***

<h2>Generated SQL Code of Example</h2>

    CREATE OR REPLACE TABLE
    "COALESCE_WORKSHOP"."CORE"."RTS_CUSTOMER" (
        "HK_CUSTOMER_H" STRING,
        "LDTS" TIMESTAMP
        COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
        "RSRC" STRING
        COMMENT 'The Record Source (RSRC) describes the source of this data.',
        "STG" STRING
        COMMENT 'The Stage (STG) references the exact source of this data, specific for record tracking.'
    )
    COMMENT = 'Customer data as defined by TPC-H'
***

            INSERT INTO
    "COALESCE_WORKSHOP"."CORE"."RTS_CUSTOMER"
    WITH
    distinct_concated_target AS (
        SELECT
        CONCAT_WS('||', "HK_CUSTOMER_H", "LDTS", "RSRC") AS "concat"
        FROM
        "COALESCE_WORKSHOP"."CORE"."RTS_CUSTOMER"
    ),
    src_new_1 AS (
        SELECT DISTINCT
        "HK_CUSTOMER_H",
        "LDTS",
        "RSRC",
        'CORE.DVSTG_CUSTOMER' AS "STG"
        FROM
        "COALESCE_WORKSHOP"."CORE"."DVSTG_CUSTOMER" "DVSTG_CUSTOMER"
        WHERE
        "DVSTG_CUSTOMER"."LDTS" > (
            SELECT
            COALESCE(
                MAX("LDTS"),
                TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS')
            )
            FROM
            "COALESCE_WORKSHOP"."CORE"."RTS_CUSTOMER"
            WHERE
            "LDTS" != TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
        )
    ),
    records_to_insert AS (
        SELECT
        "HK_CUSTOMER_H",
        "LDTS",
        "RSRC",
        "STG"
        FROM
        src_new_1
        WHERE
        "LDTS" != TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
        AND "LDTS" != TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS')
        AND CONCAT_WS('||', "HK_CUSTOMER_H", "LDTS", "RSRC") NOT IN (
            SELECT
            "concat"
            FROM
            distinct_concated_target
        )
    )
    SELECT
    "HK_CUSTOMER_H",
    "LDTS",
    "RSRC",
    "STG"
    FROM
    records_to_insert