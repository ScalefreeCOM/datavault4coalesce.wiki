The "Datavault4Coalesce: Link" node creates a link entity, connecting two or more entities, or an entity with itself.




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
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a column selector list 'Link Hashkey Column'. Select the hashkey of this Link and bring it to the right side. 
</td>
</tr>
</table>

## System Columns

No Sys Columns are added inside a Link Node.

<h1>Example</h1>

In this example the Link 'NATION_REGION_L' is being created. The source table is 'STG_NATION'. 
<br/><br/>
<img width="528" alt="Link_neu_example_1" src="https://user-images.githubusercontent.com/108732085/223102630-754933a3-5108-45db-9415-8c50f980cab2.png">

<b>Create the node:</b>

* Select the 'STG_NATION' and create the node 'NATION_REGION_L' with the node type 'Datavault by Scalefree: Link'
<br/><br/>

<img width="920" alt="Link_neu_example_2" src="https://user-images.githubusercontent.com/108732085/223103401-def3eca4-629c-4b12-bc77-ef8a2c0bfbf6.png">

<br/><br/>

* The Links name will be created automatically. Rename the Link using your naming conventions. In this case rename it to 'NATION_REGION_L'. Also while having the Note open like in the Screenshot, delete all unnecessary columns, so that you only keep the Hashkey of the Link, the foreign hashkeys of the entities and the ldts aswell as the rsrc.



<br/><br/>

<img width="1068" alt="Link_neu_example_3" src="https://user-images.githubusercontent.com/108732085/223123830-8cc99b99-1807-4db6-a78a-fd7c26f910cb.png">

<br/><br/>

* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Link Hashkey Column'
  * Select the hashkey of this Link and bring it to the right side in the 'Link Hashkey Column' section, by ticking the box and clicking on the arrow to the right
<br/><br/>

<img width="668" alt="Link_neu_example_4" src="https://user-images.githubusercontent.com/108732085/223124419-225b396f-ec53-48cd-8035-de566e2fb814.png">

<br/><br/>
* Create and run the node 
<br/><br/>

***

<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this Link is the referring Staging Table that the entities use, that you want to create a relation between.

* <b>LDTS:</b> The ldts is a system genereted column. It is set in the staging table. 

* <b>RSRC:</b> The rsrc is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to th source table.

* <b>hashed_columns:</b>

    * <i>HK_NATION_H:</i> A hashkey called 'hk_nation_h' is defined, that is taken from the staging table and used to refer to one of the entities.
   
    * <i>HK_REGION_H:</i> A hashkey called 'hk_region_h' is defined,  that is taken from the staging table and used to refer to one of the entities.
  
    * <i>HK_NATION_REGION_L:</i> The hashkey of the link. It is defined in the staging table and is calculated out of the business keys 'N_NATIONKEY' and 'N_REGIONKEY'.

***

<h2>Generated SQL Code of Example</h2>

    CREATE OR REPLACE TABLE
        "COALESCE_WORKSHOP"."CORE"."NATION_REGION_L" (
            "HK_NATION_REGION_L" STRING,
            "HK_NATION_H" STRING,
            "HK_REGION_H" STRING,
            "LDTS" TIMESTAMP
            COMMENT 'Search for existing column in source. Only in case that nothing is available, functions like GETDATE() should be used.',
            "RSRC" STRING
            COMMENT 'If available, replace with existing column from source.'
        )
        COMMENT = 'Nation data as defined by TPC-H'
***

    INSERT INTO
    "COALESCE_WORKSHOP"."CORE"."NATION_REGION_L"
    WITH
    incoming AS (
        SELECT DISTINCT
        "STG_NATION"."HK_NATION_REGION_L" AS "HK_NATION_REGION_L",
        "STG_NATION"."HK_NATION_H" AS "HK_NATION_H",
        "STG_NATION"."HK_REGION_H" AS "HK_REGION_H",
        "STG_NATION"."LDTS" AS "LDTS",
        "STG_NATION"."RSRC" AS "RSRC"
        FROM
        "COALESCE_WORKSHOP"."CORE"."STG_NATION" "STG_NATION"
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
            "COALESCE_WORKSHOP"."CORE"."NATION_REGION_L" "TGT"
            WHERE
            "SRC"."HK_NATION_REGION_L" = "TGT"."HK_NATION_REGION_L"
        ) QUALIFY ROW_NUMBER() OVER (
            PARTITION BY
            "HK_NATION_REGION_L"
            ORDER BY
            "LDTS"
        ) = 1
    )
    SELECT
    *
    FROM
    new_records