This node creates the standard satellite version 0. It contains the descriptive data, splitted by privacy, security and rate of change or the in your company defined rules.

***

## User Configuration

<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Hashkey Column</td>
<td>columnSelector</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a column selector list 'Hashkey Column'. Select the hashkey of this satellite and bring it to the right side.
</td>
</tr>
<tr>
<td>Hashdiff Column</td>
<td>columnSelector</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a column selector list 'Hashdiff Column'. Select the hashdiff of this satellite and bring it to the right side.
</td>
</tr>
<tr>
<td>Disable High-Water-Mark?</td>
<td>Boolean</td>
<td>By default, a HWM is applied in the loading script. This reduces the selected source data to only rows, where the load date is newer than the maximum load date inside the existing Satellite. See below for more details!
</td>
</tr>
</table>

***

## System Columns

No Sys Columns are added inside a Satellite v0 Node.

***

<h1>Example 1</h1>
<h2>Description</h2>

In this example we got a standard satellite v0 with non privacy data. The source table is the 'STG_CUSTOMER_WIKI'.

<b>Create the node:</b>

<img width=75% alt="Sat v0 Node" src="https://user-images.githubusercontent.com/110449204/223392981-86b765e0-c3f9-439e-aec7-0d86ce2d8296.png">
<br/><br/>

* Select the 'STG_CUSTOMER_WIKI' and create the node 'SAT_V0_STG_CUSTOMER_WIKI' with the node type 'Datavault by Scalefree: Satellite v0'
* Rename the satellite using your naming conventions. In this case rename it to 'CUSTOMER_WIKI_N0_S'
<br/><br/>

<img width=75% alt="Sat v0 Columns" src="https://user-images.githubusercontent.com/110449204/223392999-5fec2e7b-8d07-4f19-902a-60565fcb5070.png">
<br/><br/>

* Open the node and delete all unnecessary columns, so that you only keep the Hashkey, Hashdiff, LoadDate Timestamp and Record Source aswell as the right descriptive data for that satellite
<br/><br/>

<img width=75% alt="Sat v0 Column Selector" src="https://user-images.githubusercontent.com/110449204/223393010-37397921-2381-4c6f-84b5-5e4b0b7d4f33.png">
<br/><br/>

* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Hashkey Column' and 'Hashdiff Column'
  * Select the hashkey of this satellite and bring it to the right side in the 'Hashkey Column' section
  * Select the hashdiff of this satellite and bring it to the right side in the 'Hashdiff Column' section
<br/><br/>

<img width=75% alt="Sat v0 Graph" src="https://user-images.githubusercontent.com/110449204/223393025-8edae936-c22d-4d83-a978-d2062b55980c.png">
<br/><br/>

* Create and run the node
<br/><br/>

***
<h3>Disabling High-Water Mark</h3>

The High-Water Mark can be disabled safely, but typically would decrease the performance again. 

We recommend to **try a bit what works best in your environment**. You basically have three options: 
- **Keep HWM activated**, nothing needs to be done, the HWM is activated automatically. 
- **Disable the HWM entirely**: Set the toggle to true. This might reduce the performance. But maybe your stage layer already only includes the newest data. Then disabling might improve the performance.
- **Move the HWM to a previous layer**: First, you apply the previous step to disable the HWM in the Satellite v0. Then you implement some kind of mechanism in previous Nodes to ensure that only records newer than what you already processed are available there. This could be especially effective when combining with different materializations of these previous layers.

***

<h2>Generated SQL Code of Example</h2>

      CREATE OR REPLACE TABLE
        "COALESCE_WORKSHOP"."CORE"."CUSTOMER_WIKI_N0_S" (
          "HK_CUSTOMER_H" STRING,
          "HD_CUSTOMER_N_S" STRING,
          "LDTS" TIMESTAMP
          COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
          "RSRC" STRING
          COMMENT 'The Record Source (RSRC) describes the source of this data.',
          "C_ACCTBAL" NUMBER (12, 2) NOT NULL,
          "C_MKTSEGMENT" VARCHAR (10),
          "C_COMMENT" VARCHAR (117)
        )
      COMMENT = 'Customer data as defined by TPC-H'

***

      INSERT INTO
        "COALESCE_WORKSHOP"."CORE"."CUSTOMER_WIKI_N0_S"
      WITH
        latest_entries_in_sat AS (
          /* get current rows from satellite */
          SELECT
            "HK_CUSTOMER_H",
            "HD_CUSTOMER_N_S"
          FROM
            "COALESCE_WORKSHOP"."CORE"."CUSTOMER_WIKI_N0_S" QUALIFY ROW_NUMBER() OVER (
              PARTITION BY
                "HK_CUSTOMER_H"
              ORDER BY
                "LDTS" DESC
            ) = 1
        ),
        deduplicated_numbered_source AS (
          SELECT
            "STG_CUSTOMER_WIKI"."HK_CUSTOMER_H" AS HK_CUSTOMER_H,
            "STG_CUSTOMER_WIKI"."HD_CUSTOMER_N_S" AS HD_CUSTOMER_N_S,
            "STG_CUSTOMER_WIKI"."LDTS" AS LDTS,
            "STG_CUSTOMER_WIKI"."RSRC" AS RSRC,
            "STG_CUSTOMER_WIKI"."C_ACCTBAL" AS C_ACCTBAL,
            "STG_CUSTOMER_WIKI"."C_MKTSEGMENT" AS C_MKTSEGMENT,
            "STG_CUSTOMER_WIKI"."C_COMMENT" AS C_COMMENT,
            ROW_NUMBER() OVER (
              PARTITION BY
                "HK_CUSTOMER_H"
              ORDER BY
                "LDTS"
            ) as rn
          FROM
            "COALESCE_WORKSHOP"."CORE"."STG_CUSTOMER_WIKI" "STG_CUSTOMER_WIKI" QUALIFY CASE
              WHEN "HD_CUSTOMER_N_S" = LAG("HD_CUSTOMER_N_S") OVER (
                PARTITION BY
                  "HK_CUSTOMER_H"
                ORDER BY
                  "LDTS"
              ) THEN FALSE
              ELSE TRUE
            END
        )
      SELECT DISTINCT
        HK_CUSTOMER_H,
        HD_CUSTOMER_N_S,
        LDTS,
        RSRC,
        C_ACCTBAL,
        C_MKTSEGMENT,
        C_COMMENT
      FROM
        deduplicated_numbered_source
      WHERE
        NOT EXISTS (
          SELECT
            1
          FROM
            latest_entries_in_sat
          WHERE
            deduplicated_numbered_source.HK_CUSTOMER_H = latest_entries_in_sat."HK_CUSTOMER_H"
            AND deduplicated_numbered_source.HD_CUSTOMER_N_S = latest_entries_in_sat."HD_CUSTOMER_N_S"
            AND deduplicated_numbered_source.rn = 1
        )