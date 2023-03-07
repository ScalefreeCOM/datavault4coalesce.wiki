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