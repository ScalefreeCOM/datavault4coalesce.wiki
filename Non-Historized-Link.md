The "Datavault4Coalesce: Non-Historized Link" node creates a non-historized link entity, connecting two or more entities, or an entity with itself.




## User Configuration
<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Link Hashkey Column</td>
<td>string</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a column selector list 'Link Hashkey Column'. Select the hashkey of this Link.
</td>
</tr>
<tr>
<td>Source is Single Batch?</td>
<td>Boolean</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a toggle 'Source is Single Batch?'. Activate this if your source data always only hold one load_date. By activating this toggle, a QUALIFY() statement is disabled, which will then increase the loading performance. But activate only, when you can ensure your data holds only one load date!
</td>
</tr>
<tr>
<td>Disable High-Water-Mark?</td>
<td>Boolean</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a toggle 'Disable High-Water-Mark (HWM)?'. By default, a HWM is applied in the loading script. This reduces the selected source data to only rows, where the load date is newer than the maximum load date inside the existing NH-Link. See below for more details!
</td>
</tr>
</table>

## System Columns

No Sys Columns are added inside a Link Node.

<h1>Example</h1>

In this example the Non-Historized Link 'LINEITEM_NL' is being created. The source table is 'STG_LINEITEM'. 
<br/><br/>
<img width="528" alt="LINEITEM_Model_Stage_Highlighted" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/10684e04-8505-417e-b17c-d9f65b3501cd">

<b>Create the Stage Node: </b>

Create multiple Hash Columns, by selecting the following columns, and per selection, do 'right-click'->'Generate Hash Column'. Rename the output accordingly.
- **HK_LINEITEM_L**: 
    - L_ORDERKEY   
    - L_PARTKEY
    - L_SUPPKEY
    - L_LINENUMBER
- **HK_ORDER_H**:
    - L_ORDERKEY
- **HK_PART_H**:
    - L_PARTKEY
- **HK_SUPPLIER_H**: 
    - L_SUPPKEY

Additionally, rename the column **L_LINEITEM** to **DCK_LINEITEM**. *DCK* stands for *Dependant Child Key*. The Lineitem number is required to uniquely identify a row in the source object *LINEITEM*. That's why it is also part of the Link Hashkey calculation. 

This is how your Stage Node should look like (not all columns are shown):
<br/><br/>
<img width="920" alt="STG_LINEITEM_cols" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/d8084459-b945-46ce-ad56-f5823e29784a">

<b>Create the node:</b>

* Within your Node *STG_LINEITEM*, multi-select the following columns:
  * HK_LINEITEM_L
  * HK_ORDER_H
  * HK_PART_H
  * HK_SUPPLIER_H
  * DCK_LINENUMBER
  * LDTS
  * RSRC
  * L_QUANTITY
  * L_EXTENDEDPRICE
  * L_DISCOUNT
  * L_TAX
  * L_RETURNFLAG
  * L_LINESTATUS
* Then do 'right-click' -> 'Add Node' -> 'Datavault by Scalefree: Non-Historized Link'
* Rename the new Node to *LINEITEM_NL*
* Rearrange the columns in the new Node, so that the Link Hashkey is at the top, followed by the Hub Hashkeys, the Dependant Child Key, LDTS and RSRC: 
<br/><br/>

<img width="920" alt="Link_neu_example_2" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/0779c174-8ece-407e-8405-27c1a0d9ef4b">

<br/><br/>


* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector 'Link Hashkey Column'
  * Select the hashkey of this Link, *HK_LINEITEM_L*.
<br/><br/>

<img width="668" alt="Link_neu_example_4" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/12c2b189-4049-4b46-9d2c-344235399476">

<br/><br/>
* Create and run the node 
<br/><br/>

***
<h3>Disabling High-Water Mark</h3>

The High-Water Mark can be disabled safely, but typically would decrease the performance again. 

We recommend to **try a bit what works best in your environment**. You basically have three options: 
- **Keep HWM activated**, nothing needs to be done, the HWM is activated automatically. 
- **Disable the HWM entirely**: Set the toggle to true. This might reduce the performance. But maybe your stage layer already only includes the newest data. Then disabling might improve the performance.
- **Move the HWM to a previous layer**: First, you apply the previous step to disable the HWM in the NH Link. Then you implement some kind of mechanism in previous Nodes to ensure that only records newer than what you already processed are available there. This could be especially effective when combining with different materializations of these previous layers.


***

<h2>Generated SQL Code of Example</h2>

    CREATE OR REPLACE TABLE
    "COALESCE_WORKSHOP"."CORE"."LINEITEM_NL" (
        "HK_LINEITEM_L" STRING,
        "HK_ORDER_H" STRING,
        "HK_PART_H" STRING,
        "HK_SUPPLIER_H" STRING,
        "DCK_LINENUMBER" NUMBER (38, 0) NOT NULL,
        "LDTS" TIMESTAMP
        COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
        "RSRC" STRING
        COMMENT 'The Record Source (RSRC) describes the source of this data.',
        "L_QUANTITY" NUMBER (12, 2) NOT NULL,
        "L_EXTENDEDPRICE" NUMBER (12, 2) NOT NULL,
        "L_DISCOUNT" NUMBER (12, 2) NOT NULL,
        "L_TAX" NUMBER (12, 2) NOT NULL,
        "L_RETURNFLAG" VARCHAR (1) NOT NULL,
        "L_LINESTATUS" VARCHAR (1) NOT NULL
    )
    COMMENT = 'Lineitem data as defined by TPC-H'
***

        INSERT INTO
    "COALESCE_WORKSHOP"."CORE"."LINEITEM_NL"
    WITH
    incoming AS (
        SELECT DISTINCT
        "STG_LINEITEM"."HK_LINEITEM_L" AS "HK_LINEITEM_L",
        "STG_LINEITEM"."HK_ORDER_H" AS "HK_ORDER_H",
        "STG_LINEITEM"."HK_PART_H" AS "HK_PART_H",
        "STG_LINEITEM"."HK_SUPPLIER_H" AS "HK_SUPPLIER_H",
        "STG_LINEITEM"."DCK_LINENUMBER" AS "DCK_LINENUMBER",
        "STG_LINEITEM"."LDTS" AS "LDTS",
        "STG_LINEITEM"."RSRC" AS "RSRC",
        "STG_LINEITEM"."L_QUANTITY" AS "L_QUANTITY",
        "STG_LINEITEM"."L_EXTENDEDPRICE" AS "L_EXTENDEDPRICE",
        "STG_LINEITEM"."L_DISCOUNT" AS "L_DISCOUNT",
        "STG_LINEITEM"."L_TAX" AS "L_TAX",
        "STG_LINEITEM"."L_RETURNFLAG" AS "L_RETURNFLAG",
        "STG_LINEITEM"."L_LINESTATUS" AS "L_LINESTATUS"
        FROM
        "COALESCE_WORKSHOP"."CORE"."STG_LINEITEM" "STG_LINEITEM"
    ),
    new_records AS (
        SELECT
        "SRC".*
        FROM
        incoming "SRC"
        WHERE
        NOT EXISTS (
            SELECT
            1
            FROM
            "COALESCE_WORKSHOP"."CORE"."LINEITEM_NL" "TGT"
            WHERE
            "SRC"."HK_LINEITEM_L" = "TGT"."HK_LINEITEM_L"
        )
        AND "SRC"."LDTS" > (
            SELECT
            COALESCE(
                MAX("LDTS"),
                TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS')
            )
            FROM
            "COALESCE_WORKSHOP"."CORE"."LINEITEM_NL"
            WHERE
            "LDTS" != TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
        ) QUALIFY ROW_NUMBER() OVER (
            PARTITION BY
            "HK_LINEITEM_L"
            ORDER BY
            "LDTS"
        ) = 1
    )
    SELECT
    *
    FROM
    new_records