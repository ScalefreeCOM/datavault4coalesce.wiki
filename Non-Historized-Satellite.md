The "Datavault4Coalesce: Non-Historized Satellite" node creates a non-historized satellite entity, attached to a non-historized link. It is typically used, when you dont want to store all your transactional attributes within the non-historized link. E.g. some attributes need to be splitted away because of privacy reasons, or to speed up queries against the non-historized link.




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
<td>Select the hashkey column belonging to the attached parent non-historized link.
</td>
</tr>
<tr>
<td>Source is Single Batch?</td>
<td>Boolean</td>
<td>Activate this if your source data always only hold one load_date. By activating this toggle, a QUALIFY() statement is disabled, which will then increase the loading performance. But activate only, when you can ensure your data holds only one load date!
</td>
</tr>
<tr>
<td>Disable High-Water-Mark?</td>
<td>Boolean</td>
<td>By default, a HWM is applied in the loading script. This reduces the selected source data to only rows, where the load date is newer than the maximum load date inside the existing NH-Satellite. See below for more details!
</td>
</tr>
</table>

## System Columns

No Sys Columns are added inside a NH-Satellite Node.

<h1>Example</h1>

In this example the Non-Historized Satellite 'LINEITEM_NS' is being created. The source table is 'STG_LINEITEM'. This Satellite is attached to the Non-Historized Link 'LINEITEM_NL'.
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
  * LDTS
  * RSRC
  * L_SHIPDATE
  * L_COMMITDATE
  * L_RECEIPTDATE
  * L_SHIPINSTRUCT
  * L_SHIPMODE
  * L_COMMENT
* Then do 'right-click' -> 'Add Node' -> 'Datavault by Scalefree: Non-Historized Satellite'
* Rename the new Node to *LINEITEM_NS*
* Rearrange the columns in the new Node, so that the Link Hashkey is at the top, followed by LDTS and RSRC, and then the descriptive attributes: 
<br/><br/>

<img width="920" alt="Link_neu_example_2" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/49f20528-cbd1-434c-8683-fa33a3b06685">

<br/><br/>


* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector 'Hashkey Column'
  * Select the hashkey of this Satellites parent Link, *HK_LINEITEM_L*.
<br/><br/>

<img width="668" alt="Link_neu_example_4" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/81677440/38c584bd-487c-460f-8507-04e8d95b9fd0">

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
    "COALESCE_WORKSHOP"."CORE"."LINEITEM_NS" (
        "HK_LINEITEM_L" STRING NOT NULL,
        "LDTS" TIMESTAMP NOT NULL
        COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
        "RSRC" STRING NOT NULL
        COMMENT 'The Record Source (RSRC) describes the source of this data.',
        "L_SHIPDATE" DATE NOT NULL,
        "L_COMMITDATE" DATE NOT NULL,
        "L_RECEIPTDATE" DATE NOT NULL,
        "L_SHIPINSTRUCT" VARCHAR (25) NOT NULL,
        "L_SHIPMODE" VARCHAR (10) NOT NULL,
        "L_COMMENT" VARCHAR (44) NOT NULL
    )
    COMMENT = 'Lineitem data as defined by TPC-H'
***

    INSERT INTO
    "COALESCE_WORKSHOP"."CORE"."LINEITEM_NS"
    WITH
    incoming AS (
        SELECT DISTINCT
        "STG_LINEITEM"."HK_LINEITEM_L" AS "HK_LINEITEM_L",
        "STG_LINEITEM"."LDTS" AS "LDTS",
        "STG_LINEITEM"."RSRC" AS "RSRC",
        "STG_LINEITEM"."L_SHIPDATE" AS "L_SHIPDATE",
        "STG_LINEITEM"."L_COMMITDATE" AS "L_COMMITDATE",
        "STG_LINEITEM"."L_RECEIPTDATE" AS "L_RECEIPTDATE",
        "STG_LINEITEM"."L_SHIPINSTRUCT" AS "L_SHIPINSTRUCT",
        "STG_LINEITEM"."L_SHIPMODE" AS "L_SHIPMODE",
        "STG_LINEITEM"."L_COMMENT" AS "L_COMMENT"
        FROM
        "COALESCE_WORKSHOP"."CORE"."STG_LINEITEM" "STG_LINEITEM"
        WHERE
        "LDTS" > (
            SELECT
            COALESCE(
                MAX("LDTS"),
                TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS')
            )
            FROM
            "COALESCE_WORKSHOP"."CORE"."LINEITEM_NS"
            WHERE
            "LDTS" != TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS')
        ) QUALIFY ROW_NUMBER() OVER (
            PARTITION BY
            "HK_LINEITEM_L"
            ORDER BY
            "LDTS"
        ) = 1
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
            "COALESCE_WORKSHOP"."CORE"."LINEITEM_NS" "TGT"
            WHERE
            "SRC"."HK_LINEITEM_L" = "TGT"."HK_LINEITEM_L"
        )
    )
    SELECT
    *
    FROM
    new_records