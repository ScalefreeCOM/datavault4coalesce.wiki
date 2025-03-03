This node was desgined to create a V0 satellite that hangs on a reference hub. On top of this V0 satellite, a V1 satellite should be created on top to then create a reference table. The V1 satellite will extend the V0 reference satellite by virtually creating a load end date timestamp. Each reference satellite will be loaded by one source only, and just like the reference hub, it won't contain any hash keys (except the Hash diff column). 

To create a V0 referente satellite, right click on your Data Vault stage, go to Add Node and select "Reference Satellite V0" (yellow color):

![image](https://github.com/user-attachments/assets/2073922a-403e-489f-81ce-54f5b7b3a6fd)

The reference satellite should contain the reference keys of the parent reference hub, the attributes from the reference data as well as the technical attributes, and a hash-diff column generated from the attributes: 
![image](https://github.com/user-attachments/assets/300b0993-d7ea-408d-bf53-958da118bb90)

In the Data Vault config panel, the reference keys must be selected, as well as the column containing the hash-diff of the attributes:
![image](https://github.com/user-attachments/assets/5ccc14a1-caa2-4a60-9076-35d7d43b8f71)

A Disable High-Water-Mark option is given in case the user wants or not to incrementally load the satellite.

After this configuration is set, you can create and run your reference satellite V0 node.