This node creates the standard satellite version 0. It contains the descriptive data, splitted by privacy, security and rate of change or the in your company defined rules.

***

## User Configuration

<table>
  <colgroup>
    <col span="1" style="width: 20%;">
    <col span="1" style="width: 20%;">
    <col span="1" style="width: 60%;">
  </colgroup>
  <thead>
    <tr>
      <th>Config Name</th>
      <th>Config Type</th>
      <th>Explanation</th>
    </tr>
  </thead>
<tbody>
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
</tbody>
</table>

***

## System Columns

No Sys Columns are added inside a Satellite v0 Node.

***

<h1>Example 1</h1>
<h2>Description</h2>

In this example we got a standard satellite v0 with non privacy data. The source table is the 'STG_CUSTOMER_WIKI'.

<b>Create the node:</b>

<img width=75% alt="Sat v0 Node" src="https://user-images.githubusercontent.com/110449204/221156920-006b3d49-5254-4c22-aba6-4f6b82a51f99.png">
<br/><br/>

* Select the 'STG_CUSTOMER_WIKI' and create the node 'SAT_v0_CUSTOMER_WIKI' with the node type 'Datavault4Coalesce: Satellite v0'
* Rename the satellite using your naming conventions. In this case rename it to 'customer_wiki_n0_s'
<br/><br/>

<img width=75% alt="Sat v0 Columns" src="https://user-images.githubusercontent.com/110449204/221158529-c4dafa10-8734-4fd4-97f1-178b593e3691.png">
<br/><br/>

* Open the node and delete all unnecessary columns, so that you only keep the Hashkey, Hashdiff, LoadDate Timestamp and Record Source aswell as the right descriptive data for that satellite
<br/><br/>

<img width=75% alt="Sat v0 Column Selector" src="https://user-images.githubusercontent.com/110449204/221159035-1bfe0f6e-b500-436c-8144-b217042f1dfe.png">
<br/><br/>

* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Hashkey Column' and 'Hashdiff Column'
  * Select the hashkey of this satellite and bring it to the right side in the 'Hashkey Column' section
  * Select the hashdiff of this satellite and bring it to the right side in the 'Hashdiff Column' section
<br/><br/>

<img width=75% alt="Sat v0 Graph" src="https://user-images.githubusercontent.com/110449204/221164307-fc4a6b11-33a1-427e-9e46-3fe14ea6b984.png">
<br/><br/>

* Create and run the node
<br/><br/>