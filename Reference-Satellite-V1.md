This node creates a V1 satellite on top of your V0 reference satellite. It will contain an additional virtualized calculated load end date timestamp column, as well as an IS_CURRENT column. This satellite is created as a view.

To create this node, just right click your V0 satellite, go to Add Node and choose the Reference Satellite V1 (orange color):

![image](https://github.com/user-attachments/assets/b7288ef9-3d95-46bf-988d-089bbeedf600)

In the Data Vault config panel, select the reference key(s) column(s):
![image](https://github.com/user-attachments/assets/f2c12ca3-a32d-4516-8b89-5142040da9cd)

You can see in the node mapping that the LEDTS and IS_CURRENT columns were added. You can also see the calculation of each column in the Transform column: 
![image](https://github.com/user-attachments/assets/301bf058-1d19-48e1-bfe8-c65e3a5ae680)

You can now create and run your V1 reference satellite.