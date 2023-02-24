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
<h2>Description</h2>

In this example we got a multi source Hub. The source tables are 'STG_CUSTOMER_WIKI' and 'STG_ORDERS'.

<b>Create the node:</b>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/221119803-610727b7-a059-4177-9690-eda252346251.png">
<br/><br/>

* Select the 'STG_CUSTOMER_WIKI' and create the node 'HUB_CUSTOMER_WIKI' with the node type 'Datavault4Coalesce: Hub'
* Rename the Hub using your naming conventions. In this case rename it to 'customer_wiki_h'
<br/><br/>

<img width=75% alt="HUB Customer Multi Source" src="https://user-images.githubusercontent.com/110449204/221120128-45b1b39d-c624-4146-91c0-c26d1f03bb77.png">
<br/><br/>

* Open the node and delete all unnecessary columns, so that you only keep the Hashkey, Business Key, LoadDate Timestamp and Record Source
<br/><br/>

<img width=75% alt="HUB Customer Add Source" src="https://user-images.githubusercontent.com/110449204/221126554-faba8c25-9f26-4ed8-b116-ac8255bc7dda.png">
<br/><br/>

* Expand the 'Options' tab on the right side and toggle 'Multi Source' to set it to 'true'
<br/><br/>

<img width=75% alt="HUB Customer Order BK" src="https://user-images.githubusercontent.com/110449204/221120389-2d12236d-bd0b-4a24-a6c8-f87b7f7acf9d.png">
<br/><br/>

* On the left side you get to choose between 'Nodes', 'Sub Graphs' and 'Jobs', choose 'Nodes'
  * Now expand the node type 'Datavault4Coalesce: Stage' and drag and drop the second source table 'STG_ORDERS' to the right side 'Drop a table here to map to columns in the source below'
  * This will map the existing columns with matching names from the new source to the original source
  * The Business Key 'C_CUSTKEY' isn't mapped automatically, as the names differ between these two sources
  * Map them manually by clicking on the empty 'Source' field and select the 'STG_ORDERS.O_CUSTKEY', as this is the euqivilent to the 'STG_CUSTOMER_WIKI.C_CUSTKEY'
<br/><br/>

<img width=75% alt="HUB Customer Order Join" src="https://user-images.githubusercontent.com/110449204/221122529-3836f5ab-9046-4317-8053-8b14aa04dd4f.png">
<br/><br/>

* Switch from the 'Mapping' tab to the 'Join' tab in the source 'STG_ORDERS'
  * As you can see, this field is empty, which is not allowed as it can't deliver data that way
  * On the right side click 'Generate Join' and choose 'Copy to Editor' to directly write that expression to the editor
<br/><br/>

<img width=75% alt="HUB Customer Graph Lineage" src="https://user-images.githubusercontent.com/110449204/221123092-2aa74a9e-4048-459a-b0de-08197f973ada.png">
<br/><br/>

* After creating and running the Hub node, the lineage on the graph will update
<br/><br/>

<h2>Parameters</h2>

* <b>hashkey:</b>
    This hashkey column was created before inside the corresponding staging area, using the node 'Datavault4Coalesce: Stage'.

* <b>business_key:</b>
    This hub has two business keys which are both defined here. Need to map the input columns.

* <b>ldts:</b>
    Without any further expressions in the 'Transform' field, it will refer to the 'GETDATE()' expression of the Stage node.
    This leads to the usage of the actual timestamp.

* <b>rsrc:</b>
    Without any further expressions in the 'Transform' field, it will refer to the '{{source()}}' expression of the Stage node.
    This leads to the usage of the source table 'CUSTOMER' with the full qualified path in the Snowflake Database.