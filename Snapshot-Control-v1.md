In the Snapshot_v1 table you define the logic of the active snapshot dates. This all happens by the user input. The active snapshot dates are then selectable in the snapshot-based tables to get the data from these specific dates. As this entity is stored as a view, no updates or incremental loads are necessary. Also only the past snapshot dates will be selected by the view, so it won't come to a conflict with the future dates.

***

## User Configuration

As the configuration contains some kind of repetition, the fields will be explained for one case only, but is considered equal for all cases.

<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Use Logarithmic Logic</td>
<td>Toggle</td>
<td>In the Config section on the right there is a tab called 'Use Logarithmic Logic'. Expand this and you get a toggle 'Use Logarithmic Logic'. The default value is 'TRUE'. Enable this to use your individual logic to active / deactivate snapshot dates. If this is set to 'FALSE', every sdts will be seen as active.
</td>
</tr>
<td>As the configuration contains some kind of repetition, the following fields will be explained for one case only, but is considered equal for all cases.</td>
<td></td>
<td> It is the same logic for each of the following: 'Daily', 'Weekly', 'Monthly', 'Quarterly', 'Yearly'
</td>
</tr>
<tr>
<td>Keep {{...}} Snapshots forever</td>
<td>Toggle</td>
<td>In the Config section on the right there is a tab called '{{...}} Snapshot Logic'. It is only available if 'Use Logarithmic Logic' is set to 'TRUE'. It is also only available, if logically the options are not redundant. As an example, if you set 'Keep Monthly Snapshots forever' to true, the quarterly and yearly snapshots are also been kept forever, as monthly includes quarterly and yearly.
<br/>At default set to false, this will determine whether the snapshots flagged as "IS_DAILY" will be kept forever.
</td>
</tr>
<tr>
<td>Duration</td>
<td>textBox</td>
<td>In the Config section on the right there is a tab called '{{...}} Snapshot Logic'. It is only available if 'Use Logarithmic Logic' is set to 'TRUE'. It is also only available, if logically the options are not redundant. As an example, if you set 'Keep Monthly Snapshots forever' to true, this option won't be available from 'Monthly Snapshot Logic' forward, as you keep all the snapshots, and the duration is automatically set to infinite.
<br/>A default value is set. At this point you define for how long the snapshots will be kept active.
</td>
</tr>
<tr>
<td>Time Unit</td>
<td>dropdownSelector</td>
<td>In the Config section on the right there is a tab called '{{...}} Snapshot Logic'. It is only available if 'Use Logarithmic Logic' is set to 'TRUE'. It is also only available, if logically the options are not redundant. As an example, if you set 'Keep Monthly Snapshots forever' to true, this option won't be available from 'Monthly Snapshot Logic' forward, as you keep all the snapshots, and the duration is automatically set to infinite.
<br/>A default value is set. At this point you define for how long the snapshots will be kept active. At this point you set the time unit for the duration; 'DAY', 'WEEK', 'MONTH', 'QUARTER', 'YEAR'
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
<td>IS_ACTIVE</td>
<td></td>
<td>
The user defined logic will set this to 'TRUE', when one of the requirements is met. Like is it the beginning of a month within the set duration.
</td>
</tr>
<tr>
<td>IS_LATEST</td>
<td></td>
<td>
If the sdts is the latest one in the view, this value will be set tot 'TRUE'.
</td>
</tr>
<tr>
<td>IS_CURRENT_YEAR</td>
<td></td>
<td>
This defines if the sdts is within the current calendar year.
</td>
</tr>
<tr>
<td>IS_LAST_YEAR</td>
<td></td>
<td>
This defines if the sdts is within the last calendar year.
</td>
</tr>
<tr>
<td>IS_ROLLING_YEAR</td>
<td></td>
<td>
This defines if the sdts is within the relative year. So as an example, with the current date of '2022-06-07' the date '2021-08-31' is flagged as 'TRUE', '2021-06-01' will be flagged as 'FALSE'.
</td>
</tr>
<tr>
<td>IS_LAST_ROLLING_YEAR</td>
<td></td>
<td>
This defines if the sdts is within the last relative year. The logic is the same as above, but relates to the last rolling year.
</td>
</tr>
</table>

***

<h1>Example 1</h1>

<b>Create the node:</b>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223369723-f1ad501c-a05b-4f09-a352-6ae9a8731366.png">
<br/><br/>

* In the Browser, select the 'SNAPSHOT_v0_WIKI' and create a new node 'Datavault by Scalefree: Snapshot v1'
<br/><br/>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223369732-8591a604-0c66-4033-acdb-e024b863caf4.png">
<br/><br/>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223369736-d7e26a33-5e08-4e29-b071-14e6f80d0b35.png">
<br/><br/>

* Define the logic whether you want to keep all snapshot dates or use the logarithmic logic
<br/><br/>

<img width=75% alt="HUB Customer Graph" src="https://user-images.githubusercontent.com/110449204/223369749-46c341a3-24ed-428e-9977-a83b92965c26.png">
<br/><br/>

* Create the node