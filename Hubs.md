The "Datavault4Coalesce: Hub" node creates a Hub entity based on one or more stage nodes.

Features:
* Supports multi source loading
* Supports multiple updates per batch and therefor initial loading
* Using a dynamic high-water-mark to optimize loading performance of multiple loads
* Allows source mappings for deviations between source column names and hub column names


<table border = "1" cellpadding = "5">
<tr>
<th>Parameter</td>
<th>Data Type</th>
<th>Explanation</td>
</tr>
<tr>
<td>hashkey</td>
<td>string</td>
<td>Name of the hashkey column inside the stage, that should be used as PK of the Hub.
</td>
</tr>
<tr>
<td>Hub Hashkey Column</td>
<td>columnSelector</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Extend this and you get a column selector list 'Hub Hashkey Column'. Select the hashkey of the column and bring it the right side.
</td>
</tr>
<tr>
<td>business_keys</td>
<td>string | list of strings</td>
<td>Name(s) of the business key columns that should be loaded into the hub and are the input of the hashkey column. Needs to be available inside the stage node. If the names differ between multiple sources, you should define here how the business keys should be called inside the final hub model. If you use multi source, an additional step to map the business key(s), explained in the given example.
</td>
</tr>
<tr>
<td>ldts</td>
<td>timestamp</td>
<td> Name of the ldts column inside the source node.
</td>
</tr>
<tr>
<td>rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the source node.
</td>
</tr>
</table>

<h1>Example 1</h1>
<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/221119803-610727b7-a059-4177-9690-eda252346251.png">
<img width=75% alt="HUB Customer Multi Source" src="https://user-images.githubusercontent.com/110449204/221120128-45b1b39d-c624-4146-91c0-c26d1f03bb77.png">
<img width=75% alt="HUB Customer Order BK" src="https://user-images.githubusercontent.com/110449204/221120389-2d12236d-bd0b-4a24-a6c8-f87b7f7acf9d.png">
<img width=75% alt="HUB Customer Order Join" src="https://user-images.githubusercontent.com/110449204/221122529-3836f5ab-9046-4317-8053-8b14aa04dd4f.png">
<img width=75% alt="HUB Customer Graph Lineage" src="https://user-images.githubusercontent.com/110449204/221123092-2aa74a9e-4048-459a-b0de-08197f973ada.png">

<h2>Description</h2>

In this example we got a multi source Hub. The source tables are 'STG_CUSTOMER_WIKI' and 'STG_ORDERS'.

* <b>Create the node:</b>

* <b>hashkey:</b>
    This hashkey column was created before inside the corresponding staging area, using the stage macro.

* <b>business_key:</b>
    This hub has two business keys which are both defined here. Need to equal the input columns for the hashkey column.

* <b>ldts:</b>
    This would create a hub loaded from only one source, which is not uncommon.
    It uses the model 'stage_account' and since no 'bk_columns' are specified, the same
    columns as defined in 'business_keys' will be selected from the source.

* <b>rsrc:</b>
    This would create a hub loaded from only one source, which is not uncommon.
    It uses the model 'stage_account' and since no 'bk_columns' are specified, the same
    columns as defined in 'business_keys' will be selected from the source.