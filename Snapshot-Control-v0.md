This node creates the snapshot table to control snapshot-based tables like PITs. The snapshot table will hold daily snapshot start at a specific, user defined start date. The table is amterialized, thus to prevent daily loading, the end date will be set manually to pre-calculate the end date.

***

## User Configuration

<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Snapshot Start Date</td>
<td>textBox</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a text box 'Snapshot Start Date (yyyy-mm-dd)'. A default value is set. The format has to be 'yyyy-mm-dd', any other format will definitely lead to an error. This defines the start date of the SNAPSHOT_v0 table, so the oldest date available later in snapshot-based tables.
</td>
</tr>
<tr>
<td>Snapshot End Date</td>
<td>textBox</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a text box 'Snapshot End Date (yyyy-mm-dd)'. A default value is set. The format has to be 'yyyy-mm-dd', any other format will definitely lead to an error. This defines the end date of the SNAPSHOT_v0 table, so the last date that is loaded into the table.
</td>
</tr>
<tr>
<td>Daily Snapshot Time</td>
<td>textBox</td>
<td>In the Config section on the right there is a tab called 'Data Vault'. Expand this and you get a text box 'Daily Snapshot Time (hh:mm:ss)'. A default value is set. The format has to be 'hh:mm:ss', any other format will definitely lead to an error. This defines the daily snapshot time, as the values in the tables are timestamps.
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
<td>SDTS</td>
<td>2020-01-01 07:00:00 (Start Date)</td>
<td>
The sdts is the snapshot date timestamp. It is the daily snapshot date and time beginning with the user set values in the config section. It ends on the given snapshot end date.
</td>
</tr>
<tr>
<td>FORCE_ACTIVE</td>
<td>TRUE</td>
<td>
The FORCE_ACTIVE column is a boolean, basically set as true, to individually join later on in the snapshot based tables on every snapshot date. <b><i>FIXME
</td>
</tr>
<td>REPLACEMENT_SDTS</td>
<td>SDTS</td>
<td>
<b><i>FIXME
</td>
</tr>
<tr>
<td>CAPTION</td>
<td>CONCAT('Snapshot ', DATE("sdts"))</td>
<td>
The caption of the snapshot.
</td>
</tr>
<tr>
<td>IS_HOURLY</td>
<td>CASE
<br/>WHEN EXTRACT(MINUTE FROM "sdts") = 0 AND EXTRACT(SECOND FROM "sdts") = 0 THEN TRUE
<br/>ELSE FALSE</td>
<td>
In case the snapshot date timestamp is set to an full hour (hh:00:00) this value is set to 'TRUE'.
</td>
</tr>
<tr>
<td>IS_DAILY</td>
<td>CASE
<br/>WHEN EXTRACT(HOUR FROM "sdts") = 0 AND EXTRACT(MINUTE FROM "sdts") = 0 AND EXTRACT(SECOND FROM "sdts") = 0 THEN <br/>TRUE
<br/>ELSE FALSE</td>
<td>
In case the snapshot date timestamp is set to exactly 12am (00:00:00) this value is set to 'TRUE'.
</td>
</tr>
<tr>
<td>IS_BEGINNING_OF_WEEK</td>
<td>CASE
<br/>WHEN EXTRACT(DAYOFWEEK FROM  "sdts") = 1 THEN TRUE
<br/>ELSE FALSE</td>
<td>
In case the day of snapshot date is the first day of the week this value is set to 'TRUE'.
</td>
</tr>
<tr>
<td>IS_BEGINNING_OF_MONTH</td>
<td>CASE
<br/>WHEN EXTRACT(DAY FROM "sdts") = 1 THEN TRUE
<br/>ELSE FALSE</td>
<td>
In case the day of snapshot date is the first day of the month this value is set to 'TRUE'.
</td>
</tr>
<tr>
<td>IS_BEGINNING_OF_QUARTER</td>
<td>CASE
<br/>WHEN EXTRACT(DAY FROM "sdts") = 1 AND EXTRACT(MONTH FROM "sdts") in (1, 4, 7, 10) THEN TRUE
<br/>ELSE FALSE</td>
<td>
In case the day of snapshot date is the first day of the quarter (Months 1, 4, 7, 10) this value is set to 'TRUE'.
</td>
</tr>
<tr>
<td>IS_BEGINNING_OF_YEAR</td>
<td>CASE
<br/>WHEN EXTRACT(DAY FROM "sdts") = 1 AND EXTRACT(MONTH FROM "sdts") = 1 THEN TRUE
<br/>ELSE FALSE</td>
<td>
In case the month of the snapshot date is the first month of the year and the day of snapshot date is the first day of the month this value is set to 'TRUE'.
</td>
</tr>

</table>

***

<h1>Example 1</h1>

<b>Create the node:</b>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223346939-d4de3ed3-7178-4b66-82a6-937a64e545a9.png">
<br/><br/>

* In the Browser, on the left side next to 'Search...' field click on the + (plus) to create a new undependent node
* Hover over 'Create New Node' and select 'Datavault by Scalefree: Snaptshot v0'
<br/><br/>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223347584-a662148e-1234-4e1e-bfb4-2c2722fbff7c.png">
<br/><br/>

* Define the Snapshot Start Date, Snapshot End Date and Daily Snapshot Time
<br/><br/>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223347640-fa112471-a17c-4b2f-a487-b313df6ea450.png">
<br/><br/>

* Create and run the node