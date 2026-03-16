Portal Houses are two special house variants that contain portals to the overworld. Portal Houses are currently hardcoded to have the size of 12x16 (or 16x12) blocks. Since the Portal House can have its entrance on the 12 or the 16 block side, there are two different versions called `portal_house_x` (entrance on the 16 block side, just like `016012`) and `portal_house_z` (entrance on the 12 block side, just like `012016`). You need to build them in addition to the `012016` and `016012` houses because not all houses of that size are Portal Houses. 

The relative x and z position and the absolute y position of the portal inside the Portal Houses are also currently hardcoded:

The portal always has a size of 4x5 blocks, just like the smallest possible Nether Portal:
![](https://github.com/user-attachments/assets/109e39ee-1698-4c3f-9181-b96817f8fc50)

The downmost blocks of the portal always generate at y=63, so if your building generates at y=60 for example, the portal will go from the 4th layer of blocks to the 8th layer of blocks:

![](https://github.com/user-attachments/assets/122813dd-9b91-4384-b33a-1cab367e53ae)

The relative x and z position of the portal is also fixed

`portal_house_x`:

![](https://github.com/user-attachments/assets/cbd27647-cc4a-4f0a-a864-4ca09cfe0075)


`portal_house_z`:

![](https://github.com/user-attachments/assets/a57265ef-da27-4c37-a142-71ba738a5502)



