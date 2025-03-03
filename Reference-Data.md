# REFERENCE HUB

Reference Hubs, unlike Standard Hubs which use a Hub Hashkey for data integration from multiple sources, are designed to store pre-standardized reference data, often from a single source like a staging table. This eliminates the need for a Hub Hashkey, allowing the Reference Hub to directly utilize the original reference key(s) and serve as a centralized repository for clean and consistent reference data.

To create a Reference Hub, simply right click on your DV Stage table, go to Add Node and select Reference Hub: 
![image](https://github.com/user-attachments/assets/86738d71-ed08-4cf5-a790-194450eebf7b)

The Reference Hub should contain only the reference keys and the technical attributes (LDTS, RSRC). No hash keys should be present in the Reference Hub.
![image](https://github.com/user-attachments/assets/98f00228-1906-4318-abab-3bcb1c6e347a)

On the Data Vault config panel, select the columns of your Reference Hub that represent the reference keys:
![image](https://github.com/user-attachments/assets/14f20102-c9e5-4259-a105-2903481c0095)

Now you can create and run your node. 