This documentation will cover the steps required to add an additional item to the Shop. Depending on the complexity of the item some code may need to be written to handle the functionality, or it can be managed in the inspector

## How to Create an Item

1.  Navigate to `Assets > Shop` in the project tab 
![image](https://github.com/user-attachments/assets/8cfc4e93-41a0-4ca5-ae76-be11775e613c)


2. Right click in and navigate to `Create > Shop > Item`
![image](https://github.com/user-attachments/assets/062fad33-81a9-4e04-979d-961b06edba5b)


3. Fill in the details of the item in the inspector  
![image](https://github.com/user-attachments/assets/da0e7cbc-fa2e-4b80-bb88-db071e4da30d)

`Name` The name that will be displayed in the shop  
`Description` Briefly Explain what the item can do  
`Rarity` At this point this determines the starting price of the item and doesn't affect anything else  
`Upgradable` This toggle determines whether the item can be upgraded by purchasing a better version of it or if it is a one-time purchase.  

![image](https://github.com/user-attachments/assets/56663fef-a96b-4118-abf0-89b4cbb49425)  

***

## Adding Functionality to the item

There are two options to choose from for the functionality of an item. 
### Upgrades
The upgrades list will increase a specific stat which currently consist of  

`Speed`  
`Health`  
`Damage`  

When upgrading stats the value will either increase by adding the value to the stat or multiplying the stat by the value. For example
![image](https://github.com/user-attachments/assets/35371b3f-2478-4b67-a73f-17053d16b242)  

This upgrade will add 0.75 to the Damage stat when it is purchased.

**Note**: Items can have several upgrades applied to them so a single item can change the values of Speed, Damage and Health all at once.

### Trigger Event
The Trigger event is a method that will be called when the item is purchased, this allows for a more complex functionality in the item that cannot be achieved by using the upgrades list.
For example, the shotgun weapon has a trigger Event called `IncreaseBulletAmmount` which will increase the total ammount of bullets that are created when firing the weapon.
**Note: ** this will require some code to be written to create the intended functionality

To create a method for the item follow the below steps:
1. Navigate to `Assets > Prefabs > Items` in the project tab
![image](https://github.com/user-attachments/assets/60dd41d9-88eb-4f9f-8fac-1e93a075cd14)

2. Select the ItemController Prefab and open the attached `ĪtemController.cs` script.

3. Create a new public method and write the code for the item
**Example: ** The method here accesses the bleed ammmount on the `EnemyHealth` script and increases its value.  
![image](https://github.com/user-attachments/assets/bfba6de5-f87f-40e9-936e-7fa9c64e3eeb)

4. Once the method has been created return to the item you have created and click the `+` button under the trigger event.
Click the object selection and find the `ItemController` prefab  
![image](https://github.com/user-attachments/assets/6a7cba7e-369e-4d94-9d66-ecd211a7d9dc)

5. Select the Function option and navigate to `ItemController` > `"Your Method Name"`  
![image](https://github.com/user-attachments/assets/12662fad-c6c5-4718-89e5-28e2b0ac3cd6)

The Item will now run the selected method when purchased.

** Note **: Items are able to have both Trigger Events and Upgrades at the same time.

***

## How to Put the item in the Shop

1.  Open the Main Scene

2. Find the "CatShop" in the Hierarchy  
![image](https://github.com/user-attachments/assets/7631f7fd-2a44-4c55-8129-05b4f28b9c61) 

3. On the Cat Shop Script Click the + button on the items List. 

4. Choose the created item from the selection
![image](https://github.com/user-attachments/assets/aff0152a-4820-4808-bade-3e8a93ac9bd5)

The Shop should now include your item when you open the items tab of the shop.




 