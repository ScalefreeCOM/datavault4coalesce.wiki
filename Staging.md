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
<td>Hash Key Columns</td>
<td>Multi-Column Selector</td>
<td> In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a Multi-Column Selector 'Hash Key Columns'. Select each column that is a Hash Key for a specific Data Vault 2.0 entity. Do not select Hash Difference Columns. This section is only needed when multi-active data is processed. This is because in that case the calculation of the hash keys differ.
</td>
</tr>
<tr>
<td>Hash Difference Columns</td>
<td>Multi-Column Selector</td>
<td> Extend the Config tab 'Data Vault' and you get a Multi-Column Selector 'Hash Difference Columns'. Select each column that is a Hash Difference for a specific Data Vault 2.0 entity. Do not select regular Hash Key Columns. This section is only needed when multi-active data is processed. This is because in that case the calculation of the hash keys differ.
</td>
</tr>
<tr>
<td>Ghost Records</td>
<td>Toggle</td>
<td> In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a toggle button 'Generate Ghost Records'. If this is enabled (default = true) the Ghost Records will be created whith the node.
</td>
</tr>
<tr>
<td>Contains Multi-active Data</td>
<td>Toggle</td>
<td> In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a toggle button 'Contains Multi-active Data'. If this is enabled the tab for handling multi-active data will show up. Additionally the config for 'Hash Key Columns' and 'Hash Difference Columns' will appear.
</td>
</tr>
<tr>
<td>Multi-active Key column</td>
<td>Multi-Column Selector</td>
<td> In the Config section on the right there is a tab called 'Multi-Activity Config'. It is only enabled, when when the Toggle 'Contains Mult-active Data' is set to 'True'. Extend this and you get a toggle button 'Contains Multi-active Data'. Select each column that is a Multi-active Key.
</td>
</tr>
<tr>
<td>Main Hash Key column</td>
<td>columnDropdownSelector</td>
<td> In the Config section on the right there is a tab called 'Multi-Activity Config'. It is only enabled, when when the Toggle 'Contains Mult-active Data' is set to 'True'. Extend this and you get a toggle button 'Contains Multi-active Data'. Select the single Main Hash Key Column.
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
<img width=75% alt="Node Graph" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/110449204/d7d14ec0-429f-4f8c-b06a-d498d47c6ef4">
<img width=75% alt="Node STG_NATION_WIKI" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/110449204/c7fb934e-43e5-4a73-978a-d604594b1ba4">
<img width=75% alt="Multi-active Config" src="https://github.com/ScalefreeCOM/datavault4coalesce/assets/110449204/9c424e2e-be2c-4b0f-aa48-7193e0f6f887">
<h2>Description:</h2>

* <b>Source:</b> The source table that you want to use for this stage is 'ORDERS'.

* <b>LDTS:</b> The LDTS is a system genereted column. The value is set in the 'Transform' field, in this example with the SQL expression 'SYSDATE()'.

* <b>RSRC:</b> The RSRC is a system genereted column. The value is set in the 'Transform' field, in this example with the Jinja Expression '{{recordsource()}}' which refers to the source table.

* <b>hashed_columns:</b>

    * <i>HK_ORDERS_H:</i> A hashkey called 'HK_ORDERS_H' is defined, that is calculated out of the business key 'O_ORDERKEY'.
   
    * <i>HK_CUSTOMER_H:</i> A hashkey called 'HK_CUSTOMER_H' is defined, that is calculated out of the business key 'O_CUSTKEY'.

    * <i>HD_ORDERS_S:</i> A hashdiff called 'HD_ORDERS_S' is calculated out of the descriptive attributes of the source table 'ORDERS'.
   
    * <i>HK_ORDERS_CUSTOMER_L:</i> A hashkey of a Link called 'HK_ORDERS_CUSTOMER_L' is defined, that is calculated out of the business keys 'O_ORDERKEY' and 'O_CUSTKEY'.

***

<h2>Generated SQL Code of Example 1</h2>

    EXPLAIN USING text
    CREATE OR REPLACE VIEW
    "COALESCE_WORKSHOP"."CORE"."DVSTG_ORDERS" (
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
        "HK_ORDERS_CUSTOMER_L",
        "HD_ORDERS_S"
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
    IFNULL(
        SHA1(
        NULLIF(
            CAST(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                REGEXP_REPLACE(
                    REGEXP_REPLACE(
                    UPPER(
                        CONCAT(
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_ORDERKEY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        )
                        )
                    ),
                    '\n',
                    ''
                    ),
                    '\t',
                    ''
                ),
                '\v',
                ''
                ),
                '\r',
                ''
            ) AS STRING
            ),
            '^^'
        )
        ),
        '0000000000000000000000000000000000000000'
    ) AS "HK_ORDERS_H",
    IFNULL(
        SHA1(
        NULLIF(
            CAST(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                REGEXP_REPLACE(
                    REGEXP_REPLACE(
                    UPPER(
                        CONCAT(
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_CUSTKEY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        )
                        )
                    ),
                    '\n',
                    ''
                    ),
                    '\t',
                    ''
                ),
                '\v',
                ''
                ),
                '\r',
                ''
            ) AS STRING
            ),
            '^^'
        )
        ),
        '0000000000000000000000000000000000000000'
    ) AS "HK_CUSTOMER_H",
    IFNULL(
        SHA1(
        NULLIF(
            CAST(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                REGEXP_REPLACE(
                    REGEXP_REPLACE(
                    UPPER(
                        CONCAT(
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_ORDERKEY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_CUSTKEY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        )
                        )
                    ),
                    '\n',
                    ''
                    ),
                    '\t',
                    ''
                ),
                '\v',
                ''
                ),
                '\r',
                ''
            ) AS STRING
            ),
            '^^||^^'
        )
        ),
        '0000000000000000000000000000000000000000'
    ) AS "HK_ORDERS_CUSTOMER_L",
    IFNULL(
        SHA1(
        NULLIF(
            CAST(
            REGEXP_REPLACE(
                REGEXP_REPLACE(
                REGEXP_REPLACE(
                    REGEXP_REPLACE(
                    UPPER(
                        CONCAT(
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_ORDERSTATUS" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_TOTALPRICE" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_ORDERDATE" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_ORDERPRIORITY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_CLERK" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_SHIPPRIORITY" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        ),
                        '||',
                        COALESCE(
                            (
                            CONCAT(
                                '\"',
                                REPLACE(
                                REPLACE(
                                    REPLACE(
                                    TRIM(CAST("ORDERS"."O_COMMENT" AS STRING)),
                                    '\\',
                                    '\\\\'
                                    ),
                                    '"',
                                    '\"'
                                ),
                                '^^',
                                '--'
                                ),
                                '\"'
                            )
                            ),
                            '^^'
                        )
                        )
                    ),
                    '\n',
                    ''
                    ),
                    '\t',
                    ''
                ),
                '\v',
                ''
                ),
                '\r',
                ''
            ) AS STRING
            ),
            '^^||^^||^^||^^||^^||^^||^^'
        )
        ),
        '0000000000000000000000000000000000000000'
    ) AS "HD_ORDERS_S"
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
    '0000000000000000000000000000000000000000' as HK_ORDERS_H,
    '0000000000000000000000000000000000000000' as HK_CUSTOMER_H,
    '0000000000000000000000000000000000000000' as HK_ORDERS_CUSTOMER_L,
    '0000000000000000000000000000000000000000' as HD_ORDERS_S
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
    'ffffffffffffffffffffffffffffffffffffffff' as HK_ORDERS_H,
    'ffffffffffffffffffffffffffffffffffffffff' as HK_CUSTOMER_H,
    'ffffffffffffffffffffffffffffffffffffffff' as HK_ORDERS_CUSTOMER_L,
    'ffffffffffffffffffffffffffffffffffffffff' as HD_ORDERS_S