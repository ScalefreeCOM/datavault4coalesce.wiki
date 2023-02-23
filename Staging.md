The "Datavault4Coalesce: Stage" node creates the staging layer for the Data Vault model. This layer is mainly for hashing, and additionally gives the option to create derived columns, conduct prejoins, ghostrecords and add NULL values for missing columns. In addition it creates the columns ldts and rsrc for the Load Date Timestamp and Record Source. Always create one stage per source table that you want to add to the Data Vault model. The staging layer is not to harmonize data. That will be done in the later layers.


<table style="border="1" cellpadding="5px">
<tr>
<th>Parameter</th>
<th>Data Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>ldts</td>
<td>timestamp</td>
<td>Name of the column inside the source data, that holds information about the Load Date Timestamp. This column is system genereted, but doesn't contain the value yet, as you have to define it by yourself. Can also be a SQL expression. Has to be set manually in the 'Transform' field. Only in case that nothing is available, functions like GETDATE() should be used.
</td>
</tr>
<tr>
<td>rsrc</td>
<td>string</td>
<td>Name of the column inside the source data, that holds information about the Record Source. This column is system genereted, but doesn't contain the value yet, as you have to define it by yourself. Can also be a SQL expression or a static string. Has to be set manually in the 'Transform' field. If available, replace with existing column from source.
</td>
</tr>
<tr>
<td>Hashed Columns</td>
<td>string</td>
<td> Right click on the column name that has to be hashed. Select 'Generate Hash Column'. The new hash column is prenamed as 'GH'. Rename it using your naming convention. Defines the names and input for all hashkeys and hashdiffs to create. For Hashdiffs and Link Hashkeys select multiple columns using ctrl + left click, then right click and select 'Generate Hash Column'.
</td>
</tr>
<tr>
<td>Ghost Records</td>
<td>-</td>
<td> In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a toggle button 'Generate Ghost Records'. If this is enabled (default = true) the Ghost Records will be created whith the node.
</td>
</tr>
<tr>
<td>Derived Columns</td>
<td>-</td>
<td>Defines values and datatypes for derived ('added' or 'calculated') columns. The values of this columns are defined in the 'Transform', the datatype in the 'Data Type' field.
</td>
</tr>

</table>

***
<h1>Example 1</h1>
<img width=75% alt="Node Graph" src="https://user-images.githubusercontent.com/108732085/220936783-18202722-55dc-4db9-957c-f2e4ecf0f6e5.png">
<img width=75% alt="Node STG_NATION_WIKI" src="https://user-images.githubusercontent.com/108732085/220937709-9fcdd7ec-b1e6-4d6b-8869-62c6d3a851f7.png">
<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this stage is available as another with the name 'NATION', the single columns can be used with the prefix 'NATION.' and the column name.

* <b>ldts:</b> The ldts is a system genereted column. The value is set in the 'Transform' field, in this example with the SQL expression 'GETDATE()'.

* <b>rsrc:</b> The rsrc is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to th source table.

* <b>hashed_columns:</b>

    * <i>hk_nation_h:</i> A hashkey called 'hk_nation_h' is defined, that is calculated out of the business key 'N_NATIONKEY'.
   
    * <i>hk_region_h:</i> A hashkey called 'hk_region_h' is defined, that is calculated out of the business key 'N_REGIONKEY'.

    * <i>hd_nation_n_s:</i> A hashdiff called 'hd_nation_n_s' is calculated out of the descriptive attributes 'N_NAME' and 'N_COMMENT'.
   
    * <i>hk_nation_region_l:</i> A hashkey of a Link called 'hk_nation_region_l' is defined, that is calculated out of the business keys 'N_NATIONKEY' and 'N_REGIONKEY'.


<h2>Generated SQL Code of Example 1</h2>

        CREATE OR REPLACE VIEW
            "COALESCE_WORKSHOP"."CORE"."STG_NATION_WIKI" (
                "N_NATIONKEY",
                "N_NAME",
                "N_REGIONKEY",
                "N_COMMENT",
                "ldts"
                COMMENT 'Search for existing column in source. Only in case that nothing is available, functions like GETDATE() should be used.',
                "rsrc"
                COMMENT 'If available, replace with existing column from source.',
                "hk_nation_h",
                "hk_region_h",
                "hd_nation_n_s",
                "hk_nation_region_l"
            )
            COMMENT = 'Nation data as defined by TPC-H' AS
            SELECT
            "NATION"."N_NATIONKEY" AS "N_NATIONKEY",
            "NATION"."N_NAME" AS "N_NAME",
            "NATION"."N_REGIONKEY" AS "N_REGIONKEY",
            "NATION"."N_COMMENT" AS "N_COMMENT",
            GETDATE () AS "ldts",
            '"SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."NATION"' AS "rsrc",
            CAST(
                SHA1(
                NVL(CAST("NATION"."N_NATIONKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_nation_h",
            CAST(
                SHA1(
                NVL(CAST("NATION"."N_REGIONKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_region_h",
            CAST(
                SHA1(
                NVL(CAST("NATION"."N_NAME" AS VARCHAR), 'null') || '||' || NVL(CAST("NATION"."N_COMMENT" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hd_nation_n_s",
            CAST(
                SHA1(
                NVL(CAST("NATION"."N_NATIONKEY" AS VARCHAR), 'null') || '||' || NVL(CAST("NATION"."N_REGIONKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_nation_region_l"
            FROM
            "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."NATION" "NATION"
            UNION ALL
            SELECT
            0 AS N_NATIONKEY,
            '(unknown)' AS N_NAME,
            0 AS N_REGIONKEY,
            '(unknown)' AS N_COMMENT,
            TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS') AS ldts,
            '(unknown)' AS rsrc,
            '00000000000000000000000000000000' as hk_nation_h,
            '00000000000000000000000000000000' as hk_region_h,
            '00000000000000000000000000000000' as hd_nation_n_s,
            '00000000000000000000000000000000' as hk_nation_region_l
            UNION ALL
            SELECT
            -1 AS N_NATIONKEY,
            '(error)' AS N_NAME,
            -1 AS N_REGIONKEY,
            '(error)' AS N_COMMENT,
            TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS') AS ldts,
            '(error)' AS rsrc,
            'ffffffffffffffffffffffffffffffff' as hk_nation_h,
            'ffffffffffffffffffffffffffffffff' as hk_region_h,
            'ffffffffffffffffffffffffffffffff' as hd_nation_n_s,
            'ffffffffffffffffffffffffffffffff' as hk_nation_region_l

***
<h1>Example 2</h1>
<img width=75% alt="Node STG_CUST_WIKI" src="https://user-images.githubusercontent.com/110449204/220955355-e01e70d2-4301-49ce-9af9-1d6f4f81ed34.png">
<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this stage is available as another with the name 'CUSTOMER', the single columns can be used with the prefix 'CUSTOMER.' and the column name.

* <b>ldts:</b> The ldts is a system genereted column. The value is set in the 'Transform' field, in this example with the SQL expression 'GETDATE()'.

* <b>rsrc:</b> The rsrc is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to th source table.

* <b>hashed_columns:</b>
   
    * <i>hk_customer_h:</i> A hashkey called 'hk_customer_h' is defined, that is calculated out of the business key 'C_CUSTKEY'.

    * <i>hk_nation_h:</i> A hashkey called 'hk_nation_h' is defined, that is calculated out of the business key 'C_NATIONKEY'.

    * <i>hd_customer_p_s:</i> A hashdiff called 'hd_customer_p_s' is calculated out of the privacy declared descriptive attributes 'C_NAME' and 'C_ADDRESS'.

    * <i>hd_customer_n_s:</i> A hashdiff called 'hd_customer_n_s' is calculated out of the non privacy declared descriptive attributes 'C_PHONE', 'C_ACCTBAL', 'C_MKTSEGMENT' and 'C_COMMENT'.
   
    * <i>hk_customer_nation_l:</i> A hashkey of a Link called 'hk_customer_nation_l' is defined, that is calculated out of the business keys 'C_CUSTKEY' and 'C_NATIONKEY'.


<h2>Generated SQL Code of Example 2</h2>

        CREATE OR REPLACE VIEW
            "COALESCE_WORKSHOP"."CORE"."STG_CUSTOMER_WIKI" (
                "C_CUSTKEY",
                "C_NAME",
                "C_ADDRESS",
                "C_NATIONKEY",
                "C_PHONE",
                "C_ACCTBAL",
                "C_MKTSEGMENT",
                "C_COMMENT",
                "ldts"
                COMMENT 'Search for existing column in source. Only in case that nothing is available, functions like GETDATE() should be used.',
                "rsrc"
                COMMENT 'If available, replace with existing column from source.',
                "hk_customer_h",
                "hk_nation_h",
                "hd_customer_p_s",
                "hd_customer_n_s",
                "hk_customer_nation_l"
            )
            COMMENT = 'Customer data as defined by TPC-H' AS
            SELECT
            "CUSTOMER"."C_CUSTKEY" AS "C_CUSTKEY",
            "CUSTOMER"."C_NAME" AS "C_NAME",
            "CUSTOMER"."C_ADDRESS" AS "C_ADDRESS",
            "CUSTOMER"."C_NATIONKEY" AS "C_NATIONKEY",
            "CUSTOMER"."C_PHONE" AS "C_PHONE",
            "CUSTOMER"."C_ACCTBAL" AS "C_ACCTBAL",
            "CUSTOMER"."C_MKTSEGMENT" AS "C_MKTSEGMENT",
            "CUSTOMER"."C_COMMENT" AS "C_COMMENT",
            GETDATE () AS "ldts",
            '"SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."CUSTOMER"' AS "rsrc",
            CAST(
                SHA1(
                NVL(CAST("CUSTOMER"."C_CUSTKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_customer_h",
            CAST(
                SHA1(
                NVL(CAST("CUSTOMER"."C_NATIONKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_nation_h",
            CAST(
                SHA1(
                NVL(CAST("CUSTOMER"."C_NAME" AS VARCHAR), 'null') || '||' || NVL(CAST("CUSTOMER"."C_ADDRESS" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hd_customer_p_s",
            CAST(
                SHA1(
                NVL(CAST("CUSTOMER"."C_PHONE" AS VARCHAR), 'null') || '||' || NVL(CAST("CUSTOMER"."C_ACCTBAL" AS VARCHAR), 'null') || '||' || NVL(
                    CAST("CUSTOMER"."C_MKTSEGMENT" AS VARCHAR),
                    'null'
                ) || '||' || NVL(CAST("CUSTOMER"."C_COMMENT" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hd_customer_n_s",
            CAST(
                SHA1(
                NVL(CAST("CUSTOMER"."C_CUSTKEY" AS VARCHAR), 'null') || '||' || NVL(CAST("CUSTOMER"."C_NATIONKEY" AS VARCHAR), 'null')
                ) AS STRING
            ) AS "hk_customer_nation_l"
            FROM
            "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."CUSTOMER" "CUSTOMER"
            UNION ALL
            SELECT
            0 AS C_CUSTKEY,
            '(unknown)' AS C_NAME,
            '(unknown)' AS C_ADDRESS,
            0 AS C_NATIONKEY,
            '(unknown)' AS C_PHONE,
            0 AS C_ACCTBAL,
            'u' AS C_MKTSEGMENT,
            '(unknown)' AS C_COMMENT,
            TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS') AS ldts,
            '(unknown)' AS rsrc,
            '00000000000000000000000000000000' as hk_customer_h,
            '00000000000000000000000000000000' as hk_nation_h,
            '00000000000000000000000000000000' as hd_customer_p_s,
            '00000000000000000000000000000000' as hd_customer_n_s,
            '00000000000000000000000000000000' as hk_customer_nation_l
            UNION ALL
            SELECT
            -1 AS C_CUSTKEY,
            '(error)' AS C_NAME,
            '(error)' AS C_ADDRESS,
            -1 AS C_NATIONKEY,
            '(error)' AS C_PHONE,
            -1 AS C_ACCTBAL,
            '(error)' AS C_MKTSEGMENT,
            '(error)' AS C_COMMENT,
            TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS') AS ldts,
            '(error)' AS rsrc,
            'ffffffffffffffffffffffffffffffff' as hk_customer_h,
            'ffffffffffffffffffffffffffffffff' as hk_nation_h,
            'ffffffffffffffffffffffffffffffff' as hd_customer_p_s,
            'ffffffffffffffffffffffffffffffff' as hd_customer_n_s,
            'ffffffffffffffffffffffffffffffff' as hk_customer_nation_l