This node creates the standard satellite version 1. It contains the same data as the version 0 satellite, but adds the column 'ledts', which defines the end of the validation, as a new row is set to active. It also adds the 'is_active' column, which defines if a row describes the latest descriptive data. Although the columns 'ledts' and 'is_active' get updated, it is best practice, because the satellite v1 is a view and not materialized, following the insert only approach.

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
</tbody>
</table>

***

## System Columns

<table>
  <colgroup>
    <col span="1" style="width: 20%;">
    <col span="1" style="width: 40%;">
    <col span="1" style="width: 40%;">
  </colgroup>
  <thead>
    <tr>
      <th>Sys Column Name</th>
      <th>Default Value</th>
      <th>Explanation</th>
    </tr>
  </thead>
<tbody>
<tr>
<td>ledts</td>
<td>COALESCE(LEAD("{{ get_value_by_column_attribute("is_ldts") }}" - INTERVAL '1 MICROSECOND') OVER (PARTITION BY "{{ get_value_by_column_attribute("is_hk") }}" ORDER BY "{{ get_value_by_column_attribute("is_ldts") }}"),{{ datavault4coalesce__string_to_timestamp(datavault4coalesce.config.timestamp_format, datavault4coalesce.config.end_of_all_times) }})</td>
<td>The 'ledts' is the calculated load end date of a row. It is calculated when a new different row with is inserted, which contains different descriptive data to the same hashkey.
</td>
</tr>
<tr>
<td>is_current</td>
<td>CASE WHEN LEAD("{{ get_value_by_column_attribute("is_ldts") }}" - INTERVAL '1 MICROSECOND') OVER (PARTITION BY "{{ get_value_by_column_attribute("is_hk") }}" ORDER BY "{{ get_value_by_column_attribute("is_ldts") }}") IS NULL THEN TRUE ELSE FALSE END</td>
<td>The 'is_current' column indicates whether the current row is the latest one, containing the most actual data. It is calculated the same way as the 'ledts' column.
</td>
</tr>
</tbody>
</table>

***

<h1>Example 1</h1>
<h2>Description</h2>

In this example we got a standard satellite v0 with non privacy data. The source table is the 'STG_CUSTOMER_WIKI'.

<b>Create the node:</b>

<img width=75% alt="Sat v1 Node" src="https://user-images.githubusercontent.com/110449204/221170114-a94e9eea-c76d-4db1-8821-fe266d057113.png">
<br/><br/>

* Select the 'customer_wiki_n0_s' and create the node 'SAT_v1_customer_wiki_n0_s' with the node type 'Datavault4Coalesce: Satellite v1'
* Rename the satellite using your naming conventions. In this case rename it to 'customer_wiki_n1_s'
<br/><br/>

<img width=75% alt="Sat v1 Column Selector" src="https://user-images.githubusercontent.com/110449204/221170539-51dc23de-34e9-4c98-b043-dbafa8d2802c.png">
<br/><br/>

* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Hashkey Column'
  * Select the hashkey of this satellite and bring it to the right side in the 'Hashkey Column' section
<br/><br/>

<img width=75% alt="Sat v0 Graph" src="https://user-images.githubusercontent.com/110449204/221164307-fc4a6b11-33a1-427e-9e46-3fe14ea6b984.png">
<br/><br/>

* Create the node
<br/><br/>