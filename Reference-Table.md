Reference Tables are created out of a Reference Hub and one or more satellites. Reference tables have different materialization and historization methods.

For selecting the materialization of the reference table, go to Options in the config panel, and select the desired materialization:
![image](https://github.com/user-attachments/assets/961cd4cb-f4cc-441b-bb3c-69075ebdf512)

There are 3 possible historization methods for the reference tables:
1. **Full**: The entire history of the descriptive data per reference key is loaded into the reference table. 
2. **Latest**: Only the latest descriptive attribute per reference key are loaded into the reference table. No history is shown.
3. **Snapshot-based**: a set of predefined snapshot dates is used to get the valid state of descriptive data for each snapshot. A Snapshot V1 is needed for this historization method.

## Create a Reference table with Full History or Only Latest records
To create a reference table with one of the first two historization methods, you must select the reference hub and the surrounding V1 satellites. Then right click on one of those nodes and go to Join Nodes, and then select Reference Table:

![image](https://github.com/user-attachments/assets/9b2c2592-6b00-4b4b-bd51-6133ea1b3640)

Once you have created the reference table node, make sure to keep only those columns needed in the reference table. Technical attributes (like LDTS and RSRC) must come only from one entity (either reference hub or satellite), and reference keys should come only from the reference hub.

![image](https://github.com/user-attachments/assets/9e3be73c-4668-4911-b236-3f023b52c1ac)

In the Data Vault config panel, you must select the columns that correspond to the reference key. This must be done for any of the selected historization methods.

![image](https://github.com/user-attachments/assets/24df212a-8903-41b0-bf41-fe1d6da145e4)

## Create a Reference table with a Snapshot-based historization
To create a reference table with a Snapshot-based materialization, select the Hub, Satellite V1 and Snapshot V1 nodes. Then right click on one of the selected nodes, go to Join Nodes and select the Reference Table node:

![image](https://github.com/user-attachments/assets/7e223b5d-3310-4c55-9fe7-687bd762b5d9)

Then, open the node and choose the Snapshot-based historization method:

![image](https://github.com/user-attachments/assets/c472390f-1483-497c-8f76-f59d1fb42566)

After selecting the Snapshot-based historization method, a new config option will open, where you will need to select the SDTS column:

![image](https://github.com/user-attachments/assets/0a544ac4-bc85-4c28-9afa-3948ee5fdd55)


Ready! Now you can create and run your Reference table.



