The 'Datavault by Scalefree: Stage' node creates the staging layer for the Data Vault model. This layer is mainly for hashing, and additionally gives the option to create derived columns, conduct prejoins, ghostrecords and add NULL values for missing columns. In addition it creates the columns LDTS and RSRC for the Load Date Timestamp and Record Source. Always create one stage per source table that you want to add to the Data Vault model. The staging layer is not to harmonize data. That will be done in the later layers.

***

## User Configuration

<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Ghost Records</td>
<td>Toggle</td>
<td> In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a toggle button 'Generate Ghost Records'. If this is enabled (default = true) the Ghost Records will be created whith the node.
</td>
</tr>

</table>

***

## System Columns

<table style="border="1 cellpadding="5px">
<tr>
<th>Sys Column Name</th>
<th>Default Value</th>
<th>Explanation</th>
</tr>
<tr>
<td>LDTS</td>
<td>SYSDATE()</td>
<td>The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse. This column doesn't contain the value yet, as you have to define it by yourself. Best would be a column already available within the source data that has a technical arrival timestamp. Only in case that nothing is available, functions like GETDATE() should be used.
</td>
</tr>
<tr>
<td>RSRC</td>
<td>{{ record_source() }}</td>
<td>The Record Source (RSRC) describes the source of this data. Inserts the location of the underlying source data to be used as a record source column. Should be replaced with more detailed information if available, for example the storage location within a data lake. 
</td>
</tr>

</table>

***
<h1>Example 1</h1>
<img width=75% alt="Node Graph" src="https://user-images.githubusercontent.com/110449204/223377379-cf18fc2a-7931-41f3-b80d-b85ee9c99da3.png">
<img width=75% alt="Node STG_NATION_WIKI" src="https://user-images.githubusercontent.com/110449204/223377383-a722adef-23fc-479e-aa75-98a2605fd253.png">
<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this stage is available as another with the name 'NATION', the single columns can be used with the prefix 'NATION.' and the column name.

* <b>LDTS:</b> The LDTS is a system genereted column. The value is set in the 'Transform' field, in this example with the SQL expression 'SYSDATE()'.

* <b>RSRC:</b> The RSRC is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to the source table.

* <b>hashed_columns:</b>

    * <i>HK_NATION_H:</i> A hashkey called 'HK_NATION_H' is defined, that is calculated out of the business key 'N_NATIONKEY'.
   
    * <i>HK_REGION_H:</i> A hashkey called 'HK_REGION_H' is defined, that is calculated out of the business key 'N_REGIONKEY'.

    * <i>HD_NATION_N_S:</i> A hashdiff called 'HD_NATION_N_S' is calculated out of the descriptive attributes 'N_NAME' and 'N_COMMENT'.
   
    * <i>HK_NATION_REGION_L:</i> A hashkey of a Link called 'HK_NATION_REGION_L' is defined, that is calculated out of the business keys 'N_NATIONKEY' and 'N_REGIONKEY'.

***

<h2>Generated SQL Code of Example 1</h2>

        CREATE OR REPLACE VIEW
        "COALESCE_WORKSHOP"."CORE"."STG_NATION_WIKI" (
            "N_NATIONKEY",
            "N_NAME",
            "N_REGIONKEY",
            "N_COMMENT",
            "LDTS"
            COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
            "RSRC"
            COMMENT 'The Record Source (RSRC) describes the source of this data.',
            "HK_NATION_H",
            "HK_REGION_H",
            "HD_NATION_N_S",
            "HK_NATION_REGION_L"
        )
        COMMENT = 'Nation data as defined by TPC-H' AS
        SELECT
        "NATION"."N_NATIONKEY" AS "N_NATIONKEY",
        "NATION"."N_NAME" AS "N_NAME",
        "NATION"."N_REGIONKEY" AS "N_REGIONKEY",
        "NATION"."N_COMMENT" AS "N_COMMENT",
        GETDATE () AS "LDTS",
        '"SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."NATION"' AS "RSRC",
        CAST(
            SHA1(
            NVL(CAST("NATION"."N_NATIONKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_NATION_H",
        CAST(
            SHA1(
            NVL(CAST("NATION"."N_REGIONKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_REGION_H",
        CAST(
            SHA1(
            NVL(CAST("NATION"."N_NAME" AS VARCHAR), 'null') || '||' || NVL(CAST("NATION"."N_COMMENT" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HD_NATION_N_S",
        CAST(
            SHA1(
            NVL(CAST("NATION"."N_NATIONKEY" AS VARCHAR), 'null') || '||' || NVL(CAST("NATION"."N_REGIONKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_NATION_REGION_L"
        FROM
        "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."NATION" "NATION"
        UNION ALL
        SELECT
        0 AS N_NATIONKEY,
        '(unknown)' AS N_NAME,
        0 AS N_REGIONKEY,
        '(unknown)' AS N_COMMENT,
        TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS') AS LDTS,
        '(unknown)' AS RSRC,
        '00000000000000000000000000000000' as HK_NATION_H,
        '00000000000000000000000000000000' as HK_REGION_H,
        '00000000000000000000000000000000' as HD_NATION_N_S,
        '00000000000000000000000000000000' as HK_NATION_REGION_L
        UNION ALL
        SELECT
        -1 AS N_NATIONKEY,
        '(error)' AS N_NAME,
        -1 AS N_REGIONKEY,
        '(error)' AS N_COMMENT,
        TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS') AS LDTS,
        '(error)' AS RSRC,
        'ffffffffffffffffffffffffffffffff' as HK_NATION_H,
        'ffffffffffffffffffffffffffffffff' as HK_REGION_H,
        'ffffffffffffffffffffffffffffffff' as HD_NATION_N_S,
        'ffffffffffffffffffffffffffffffff' as HK_NATION_REGION_L

***
<h1>Example 2</h1>
<img width=75% alt="Node STG_ORDERS_WIKI" src="https://user-images.githubusercontent.com/110449204/223382221-7cfb592b-106c-4ad8-9980-0a2fc3c04955.png">
<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this stage is available as another with the name 'ORDERS', the single columns can be used with the prefix 'ORDERS.' and the column name.

* <b>LDTS:</b> The LDTS is a system genereted column. The value is set in the 'Transform' field, in this example with the SQL expression 'GETDATE()'.

* <b>RSRC:</b> The RSRC is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to th source table.

* <b>hashed_columns:</b>
   
    * <i>HK_ORDERS_H:</i> A hashkey called 'HK_ORDERS_H' is defined, that is calculated out of the business key 'O_ORDERKEY'.

    * <i>HK_CUSTOMER_H:</i> A hashkey called 'HK_CUSTOMER_H' is defined, that is calculated out of the business key 'O_CUSTKEY'.

    * <i>HD_ORDERS_N_S:</i> A hashdiff called 'HD_ORDERS_N_S' is calculated out of the non privacy declared descriptive attributes 'O_ORDERSTATUS', 'O_TOTALPRICE', O_OR'DERDATE, 'O_ORDERPRIORITY', 'O_CLERK', 'O_SHIPPRIORITY' and 'O_COMMENT'.
   
    * <i>HK_ORDERS_CUSTOMER_L:</i> A hashkey of a Link called 'HK_ORDERS_CUSTOMER_L' is defined, that is calculated out of the business keys 'O_ORDERKEY' and 'O_CUSTKEY'.

***

<h2>Generated SQL Code of Example 2</h2>

        CREATE OR REPLACE VIEW
        "COALESCE_WORKSHOP"."CORE"."STG_ORDERS_WIKI" (
            "O_ORDERKEY",
            "O_CUSTKEY",
            "O_ORDERSTATUS",
            "O_TOTALPRICE",
            "O_ORDERDATE",
            "O_ORDERPRIORITY",
            "O_CLERK",
            "O_SHIPPRIORITY",
            "O_COMMENT",
            "LDTS"
            COMMENT 'The Load Date Timestamp (LDTS) describes when this data first arrived in the Data Warehouse.',
            "RSRC"
            COMMENT 'The Record Source (RSRC) describes the source of this data.',
            "HK_ORDERS_H",
            "HK_CUSTOMER_H",
            "HD_ORDERS_N_S",
            "HK_ORDERS_CUSTOMER_L"
        )
        COMMENT = 'Orders data as defined by TPC-H' AS
        SELECT
        "ORDERS"."O_ORDERKEY" AS "O_ORDERKEY",
        "ORDERS"."O_CUSTKEY" AS "O_CUSTKEY",
        "ORDERS"."O_ORDERSTATUS" AS "O_ORDERSTATUS",
        "ORDERS"."O_TOTALPRICE" AS "O_TOTALPRICE",
        "ORDERS"."O_ORDERDATE" AS "O_ORDERDATE",
        "ORDERS"."O_ORDERPRIORITY" AS "O_ORDERPRIORITY",
        "ORDERS"."O_CLERK" AS "O_CLERK",
        "ORDERS"."O_SHIPPRIORITY" AS "O_SHIPPRIORITY",
        "ORDERS"."O_COMMENT" AS "O_COMMENT",
        SYSDATE() AS "LDTS",
        '"SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."ORDERS"' AS "RSRC",
        CAST(
            SHA1(
            NVL(CAST("ORDERS"."O_ORDERKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_ORDERS_H",
        CAST(
            SHA1(
            NVL(CAST("ORDERS"."O_CUSTKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_CUSTOMER_H",
        CAST(
            SHA1(
            NVL(CAST("ORDERS"."O_ORDERSTATUS" AS VARCHAR), 'null') || '||' || NVL(CAST("ORDERS"."O_TOTALPRICE" AS VARCHAR), 'null') || '||' || NVL(CAST("ORDERS"."O_ORDERDATE" AS VARCHAR), 'null') || '||' || NVL(
                CAST("ORDERS"."O_ORDERPRIORITY" AS VARCHAR),
                'null'
            ) || '||' || NVL(CAST("ORDERS"."O_CLERK" AS VARCHAR), 'null') || '||' || NVL(
                CAST("ORDERS"."O_SHIPPRIORITY" AS VARCHAR),
                'null'
            ) || '||' || NVL(CAST("ORDERS"."O_COMMENT" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HD_ORDERS_N_S",
        CAST(
            SHA1(
            NVL(CAST("ORDERS"."O_ORDERKEY" AS VARCHAR), 'null') || '||' || NVL(CAST("ORDERS"."O_CUSTKEY" AS VARCHAR), 'null')
            ) AS STRING
        ) AS "HK_ORDERS_CUSTOMER_L"
        FROM
        "SNOWFLAKE_SAMPLE_DATA"."TPCH_SF1"."ORDERS" "ORDERS"
        UNION ALL
        SELECT
        0 AS O_ORDERKEY,
        0 AS O_CUSTKEY,
        'u' AS O_ORDERSTATUS,
        0 AS O_TOTALPRICE,
        TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS') AS O_ORDERDATE,
        '(unknown)' AS O_ORDERPRIORITY,
        '(unknown)' AS O_CLERK,
        0 AS O_SHIPPRIORITY,
        '(unknown)' AS O_COMMENT,
        TO_TIMESTAMP('0001-01-01T00:00:01', 'YYYY-MM-DDTHH24:MI:SS') AS LDTS,
        '(unknown)' AS RSRC,
        '00000000000000000000000000000000' as HK_ORDERS_H,
        '00000000000000000000000000000000' as HK_CUSTOMER_H,
        '00000000000000000000000000000000' as HD_ORDERS_N_S,
        '00000000000000000000000000000000' as HK_ORDERS_CUSTOMER_L
        UNION ALL
        SELECT
        -1 AS O_ORDERKEY,
        -1 AS O_CUSTKEY,
        'e' AS O_ORDERSTATUS,
        -1 AS O_TOTALPRICE,
        TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS') AS O_ORDERDATE,
        '(error)' AS O_ORDERPRIORITY,
        '(error)' AS O_CLERK,
        -1 AS O_SHIPPRIORITY,
        '(error)' AS O_COMMENT,
        TO_TIMESTAMP('8888-12-31T23:59:59', 'YYYY-MM-DDTHH24:MI:SS') AS LDTS,
        '(error)' AS RSRC,
        'ffffffffffffffffffffffffffffffff' as HK_ORDERS_H,
        'ffffffffffffffffffffffffffffffff' as HK_CUSTOMER_H,
        'ffffffffffffffffffffffffffffffff' as HD_ORDERS_N_S,
        'ffffffffffffffffffffffffffffffff' as HK_ORDERS_CUSTOMER_L