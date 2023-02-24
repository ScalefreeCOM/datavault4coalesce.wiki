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

