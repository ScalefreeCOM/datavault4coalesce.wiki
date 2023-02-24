The "Datavault4Coalesce: Hub" node creates a link entity, connecting two or more entities, or an entity with itself.




## User Configuration
<table style="border="1 cellpadding="5px">
<tr>
<th>Config Name</th>
<th>Config Type</th>
<th>Explanation</th>
</tr>
<tr>
<td>Link Hashkey Column</td>
<td>string</td>
<td>Name of the link hashkey column of the Link. Should got calculated out of all business keys inside the link. 
</td>
</tr>
<tr>
<td>Foreign Hashkeys</td>
<td>string</td>
<td>Name of the hashkey columns that refer to the other Link entities. All hashkey columns must be available inside the stage area. One oolumn per refered entitiy. 
</td>
</tr>
<tr>
</td>
</tr>
<tr>
<td>ldts</td>
<td>timestamp</td>
<td> Name of the ldts column inside the Link. The defined ldts of the stage will be used.
</td>
</tr>
<tr>
<td>rsrc</td>
<td>string</td>
<td>Name of the rsrc column inside the Link. The defined rsrc of the stage will be used.
</td>
</tr>
</table>

## System Columns

No Sys Columns are added inside a Link Node.

<h1>Example 1</h1>

<h2>Description</h2>
In this example a Link is being created. The source table is 'STG_REGION'. 

<b>Create the node:</b>

* Select the 'STG_CUSTOMER_WIKI' and create the node 'LINK_STG_CUSTOMER_WIKI' with the node type 'Datavault4Coalesce: Link'
<br/><br/>

<img width=75% src="https://user-images.githubusercontent.com/108732085/221168695-91e8f259-c1ca-4473-b472-c3da575119f8.png">
<br/><br/>



* Rename the Link using your naming conventions. In this case rename it to 'customer_wiki_l'
<br/><br/>

<img width=75% src="https://user-images.githubusercontent.com/108732085/221169100-c5298dcc-49ff-4aef-956a-805c62521a57.png">
<br/><br/>



* Open the node and delete all unnecessary columns, so that you only keep the Hashkey of the Link, the foreign hashkeys of the entities and the ldts aswell as the rsrc.
<br/><br/>

<img width=75% src="https://user-images.githubusercontent.com/108732085/221172044-54088e99-9f19-4781-be79-baa9e2ee0daa.png">
<br/><br/>

* In the Config section on the right there is a tab called 'Data Vault'
* Expand this and you get a column selector list 'Hashkey Column' and 'LoadDateTimeStamp Column'
  * Select the hashkey of this Link and bring it to the right side in the 'Hashkey Column' section
  * Select the ldts of this Link and bring it to the right side in the 'LoalDateTimestamp Column' section
<br/><br/>

<img width=75% src="https://user-images.githubusercontent.com/108732085/221172614-c09c3e4b-9620-421c-b331-44585172e45f.png">

* <b>link_hashkey:</b> 
    * <i>:</i> 
* <b>foreign_hashkeys:</b>
    * <i></i> 
* <b>source_models:</b>
    * 


<h1>Example 2</h1>

    



<h2>Description</h2>


* <b>link_hashkey:</b> 
    * <i>:</i> 
* <b>foreign_hashkeys:</b>
    * <i></i> 
* <b>source_models:</b>
    *  
    * 

