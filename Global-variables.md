# Global Variables

Datavault4Coalesce by Scalefree is highly customizable by using many global variables. Since they are applied on multiple levels, a high rate of standardization across your data vault 2.0 solution is guaranteed.

---

## Prerequisites

 The default values of those variables are set inside the macros section. You get there by opening your Coalesce environment, then clicking on the settings symbol in the lower left of your screen named "Build Settings" and in the tab that opens up you find the macros section. It's best practice to configure your variables by setting a namespace. 
 The variables are set in a json-type format, so there is always a key and the referring value. The key is the name of the variable. 
 
 Here's some example code, on how to set the namespace and how to set variables: 

    {%- set datavault4coalesce = namespace(

        config = {
        "ldts_alias": "LDTS",
        "rsrc_alias": "RSRC", 
        "ledts_alias": "LEDTS", 
        "snapshot_trigger_column": "IS_ACTIVE",
        "sdts_alias": "SDTS", 
        "is_current_col_alias": "IS_CURRENT", 
        "hashkey_input_case_sensitive": "FALSE", 
        "hashdiff_input_case_sensitive": "TRUE",
        "copy_rsrc_ldts_input_columns": "false",  
        "beginning_of_all_times": "0001-01-01T00:00:01", 
        "end_of_all_times": "8888-12-31T23:59:59",
        "timestamp_format": "YYYY-MM-DDTHH24:MI:SS", 
        "default_unknown_rsrc": "SYSTEM", 
        "default_error_rsrc": "ERROR", 
        "error_value__STRING": "'(error)'", 
        "error_value_alt__STRING": "'e'", 
        "unknown_value__STRING": "'(unknown)'",
        "unknown_value_alt__STRING": "'u'"
        }

    ) -%}

---

## Variables and their usages
All the following variables are __prefixed with the name of the namespace, in this example *datavault4coalesce.*__

To use the variables, you call the namespace (datavault4coalesce) seperated by a dot, then the dictionary of the variables (config) and then the variable you want to call.

So if you wan to call the variable ldts_alias you would use __*datavault4coalesce.config.ldts_alias*__

### Column aliases

<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>ldts_alias</td>
<td>Stage, DV entities</td>
<td>The name of the load-date column in all DV entities. Is generated in the staging area. </td>
</tr>
<tr>
<td>rsrc_alias</td>
<td>Stage, DV entities</td>
<td>The name of the record-source column in all DV entities. Is generated in the staging area. </td>
</tr>
<tr>
<td>ledts_alias</td>
<td>Version 1 Satellites</td>
<td>The name of the load-end date column in version 1 Satellites and MA-Satellites. </td>
</tr>
<tr>
<td>sdts_alias</td>
<td>Snapshot Table, PITs</td>
<td>The name of the snapshot-date column in the snapshot table (+view) and all PITs. </td>
</tr>
<tr>
<td>snapshot_trigger_ column</td>
<td>Snapshot Table, PITs, Post-Hook</td>
<td>The name of the column that shows the activation state of single snapshots. </td>
</tr>
<tr>
<td>is_current_col_alias</td>
<td>Version 1 Satellites</td>
<td>The name of the column that indicates the current row per hashkey. </td>
</tr>
</table>


### Hash Configuration
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>hash_input_ case_sensititve</td>
<td>Stage</td>
<td>Whether the input for hashkey calculation should be case sensitive or not. </td>
</tr>
<tr>
<td>hash_passthrough_ input_transformations</td>
<td>Stage</td>
<td>Whether the transformations of hash input columns should be applied in hash calculation or not. </td>
</tr>
</table>

### Ghost Record and Zero Key Configuration
<table border="1" cellpadding = "5">

<tr>
<th>Name</th>
<th>Usage</th>
<th>Explanation</th>
</tr>
<tr>
<td>beginning_of_ all_times</td>
<td>Stage, Satellites, PIT</td>
<td>The timestamp that represents your earliest technical timestamp. </td>
</tr>
<tr>
<td>end_of_all_times</td>
<td>Stage, Version 1 Satellites, PIT</td>
<td>The timestamp that represents your latest technical timestamp. We recommend to not use the maximum possible timestamp of your database. </td>
</tr>
<tr>
<td>timestamp_format</td>
<td>Stage, Version 1 Satellites, PIT</td>
<td>The timestamp format of the two previous variables. </td>
</tr>
<tr>
<td>default_unknown_rsrc</td>
<td>Stage</td>
<td>The default unknown value for the record source column you want to use. </td>
</tr>
<tr>
<td>default_error_rsrc</td>
<td>Stage</td>
<td>The default error value for the record source column you want to use. </td>
</tr>
<tr>

### Datatype specific default values
For each datatype there is a default unknown and error value defined. Additionally, an alternative, usually much shorter value is defined. See the applied default values in the table below.
<table border="1" cellpadding = "5">

<tr>
<th>Datatype</th>
<th>Error Value</th>
<th>Error Value alt.</th>
<th>Unknown Value</th>
<th>Unknown Value alt.</th>
</tr>
<tr>
<td>STRING</td>
<td>(error)</td>
<td>e</td>
<td>(unknown)</td>
<td>u</td>
</table>
Those values are best changed by adding a config item to the datavault4coalesce namespace inside your coalesce project. This needs to be called following this pattern: `<error|unknown>_value_<(alt)>__<datatype>`. If you want to change the default alternative error value for datatype STRING, you would need to set the global variable `error_value_alt__STRING` to your desrired value.