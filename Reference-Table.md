Reference Tables are created out of a Reference Hub and one or more satellites. A snapshot table can be included in case the user selects a Snapshot-based historization. 

There are 3 possible historization methods for the reference tables:
1. Full: The entire history of the descriptive data per reference key is loaded into the reference table. 
2. Latest: Only the latest descriptive attribute per reference key are loaded into the reference table. No history is shown.
3. Snapshot-based: a set of predefined snapshot dates is used to get the valid state of descriptive data for each snapshot. 

To create a reference table with one of the first two historization methods, you must select the reference hub and the surrounding V1 satellites. Then right click on one of those nodes and go to Join Nodes, and then select Reference Table:
![image](https://github.com/user-attachments/assets/9b2c2592-6b00-4b4b-bd51-6133ea1b3640)

Once you have created the reference table node, make sure to keep only those columns needed in the reference table. Technical attributes (like LDTS and RSRC) must come only from one entity (either reference hub or satellite), and reference keys should come from the reference hub.
![image](https://github.com/user-attachments/assets/9e3be73c-4668-4911-b236-3f023b52c1ac)
