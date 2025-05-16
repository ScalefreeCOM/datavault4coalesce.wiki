This node creates an effectivity satellite version 0. It should be applied 'on top' of the staging layer, and is either connected to a Hub or a Link.

The purpose of an effectivity satellite is to capture whether an object or relationship disappears in the source system. Technically, one effectivity satellite always tracks the appearances of one hashkey, either a hub hashkey for business objects, or a link hashkey for relationships. If the hub or link is loaded by multiple sources, create **one effectivity satellite for each source**.

## Disclaimer

This effectivity satellite is designed to identify and track deletions and appearances of hashkeys inside source objects. It only works if the source data delivery always includes a full load of the data. It does not work, if the data delivery only includes deltas.

Features:
* Can handle multiple updates per batch, without losing intermediate changes. Therefore initial loading is supported. Effectivity is properly calculated for each batch.
* Using a dynamic high-water-mark to optimize loading performance of multiple loads.

### Version 1 Satellite

There is no specific Effectivity Satellite v1 macro. To calculate load end dates of effectivity data, the [Standard Satellite v1](https://github.com/ScalefreeCOM/datavault4coalesce/wiki/Standard-Satellite-v1/) should be used.

***

## User Configuration

In the "Config" section on the right hand-side, expand section "Data Vault" to modify the following configurations for the node:

<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>

<tr>
<td>Tracked Hashkey</td>
<td>columnSelector</td>
<td>Select the hashkey which should be used for tracking effectivity.
</td>
</tr>

<tr>
<td>Disable High-Water-Mark?</td>
<td>Boolean</td>
<td>By default, a HWM is applied in the loading script. This reduces the selected source data to only rows, where the load date is newer than the maximum load date inside the existing Satellite.
</td>
</tr>

<tr>
<td>Source Data is Single Batch</td>
<td>Boolean</td>
<td>Performance boost for single source loads. Set this to FALSE only if source contains multiple batches. Model will get slower if set to FALSE, even if source only holds one batch.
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
<td>---</td>
<td>Determines whether a hashkey appeared or disappeared in the load. Is of type boolean.
</td>
</tr>
</table>

***

<h1>Example 1</h1>
<h2>Description</h2>

In this example we got a stage named 'STG_CUSTOMER_WIKI'.

<b>Create the node:</b>

<img width=75% alt="Eff Sat Node" src="https://github.com/user-attachments/assets/0e136499-c51d-4e83-9e37-ce2ee910e31e" />
<br/><br/>


* Select the 'STG_CUSTOMER_WIKI' and create the node 'EFF_SATV0_STG_CUSTOMER_WIKI' with the node type 'Datavault by Scalefree: Effectivity Satellite V0'
* Rename the satellite using your naming conventions. In this case rename it to 'CUSTOMER_WIKI_ES'
<br/><br/>

<img width=75% alt="Eff Sat Node open" src="https://github.com/user-attachments/assets/80fd2d0e-4243-4c9a-a80c-1f86356ac2f1" />
<br/><br/>

* Open the node and delete all unnecessary columns, so that you only keep the Hashkey, LoadDate Timestamp, Record Source and the system column is_active.
* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Tracked Hashkey'
  * Select the to be tracked hashkey and bring it to the right side.
* Create and run the node
<br/><br/>