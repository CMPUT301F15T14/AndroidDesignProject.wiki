# Use Cases

### Inventory

***

>**Use Case: EditItemStatusInInventory**

>Participating Actors: Owner

>Goal: remove, add or edit item status which in Inventory list. Status include name, quantity, quality, category and share or not share.

>Trigger: Press the button Edit in Inventory activity.

>Precondition:

>Postcondition: On success, the item added in inventory or changed name, quantity,quality category or move to share list.

>Basic Flow: 

>1. In Inventory activity, owner press the Edit button.

>2. The item list enter editable status and owner can edit the item status.

>3. After edit item status, press button “Finish”.

>4. Pop up a dialog, shows “Save” and “Cancel”. If choose Save, then save the changing for item status, otherwise give up the changing for item status.

>Exceptions:

>If owner changed the status with no different with previous status, then clicked “Save”. It could be replace the old status but with nothing changed.


>**Use Case: ViewInventory**

>Participating Actors: Owner.

>Goal: View items in inventory and items’ details.

>Trigger: Press Inventory button.

>Precondition: Inventory activity exist.

>Postcondition: On success, list all items and its’ details. Detail includes name, quantity, quality, category and shareable or non-shareable.

>Basic Flow: 

>1.Owner press Inventory button.

>2.Enter Inventory activity
List all items with the details.(Detail includes name , quantity, quality, category and shareable)

>Exceptions: Detail doesn’t show if there is no item in inventory.


>**Use Case: ViewEachItemInInventory**

>Participating Actors: Owner

>Goal: View each item and it’s detail(s) in inventory.

>Trigger: Press item which owner want to view

>Precondition: item must be exist in inventory

>Postcondition: On success, entering a new activity, and this view shows the item detail(s). Details include name, quantity, quality, category and shareable.

>Basic Flow: 

>1.In inventory, owner press item which need to view.

>2.Enter a new view, list details about this item. Item’s name is the view’s name.


>Exceptions: no item in inventory.


>**Use Case: ItemListsInInventory**

>Participating Actors: Owner

>Goal:  Owner has 2 lists of item in inventory, one for public and another for private. The one for public could be shareable or non-shareable. Another for private could be for trade or non-trade.

>Trigger: Two button in Inventory view. One named “Public Item” and another named “Private Item”. Press “Public Item” and enter public item list to view public items. Or press “Private Item” and enter private item list to view private item list to view private items. 

>Precondition:

>Postcondition: On success, two lists show different items for different group users(some user is public and friends of owner could be identity as private user)

>Basic Flow: 

>1.In inventory view.

>2.Press “Public Item” and enter public item list and it shows the items which can use as share and could be viewed by all users in this app.

>3.Back to inventory view.

>4.Press “Private Item” and enter private item list and it shows the items which can use as trade and only could be viewed by owner or owner’s friends in this app.

>Exceptions:



>**Use Case: EditNModifyItemInInventory**

>Participating Actors: Owner

>Goal: Edit and modify these items which in inventory.

>Trigger: Edit button in Inventory view

>Precondition: For removing, item must be exist in inventory.

>Postcondition: On success, items in inventory can be removed or added in inventory.

>Basic Flow: 

>1.Enter Inventory view.

>2.Press “Edit” button to remove one item or add one new item into inventory

>3.After edit or modify this item, pop up a dialog to show that “Save the edit/modify”. Click “Yes”, it will save this item on the list, otherwise, it will give up the editing or modifying. 

>Exceptions: remove action cannot be done if there is no item in inventory. If owner added an exist item in inventory,  this item will not on the list and only change the number of quantity for this item.

***


### Friends

### Browse Search Inventories of Friends

### Trade with Friends

### Photographs of Items

***

>**AttachPhotographToItem**

>_Participating Actors:_ Owner

>_Goal:_ Owner attaches a photograph to their item

>_Trigger:_ Owner edits Details on item, or Creates new item and clicks the "Add Image" button

>_Precondition:_ Owner has a photograph saved on their device

>_Postcondition:_ On success, a photograph is added to item details

>_Basic Flow:_ 

>1. System opens Device's Photo Gallery and prompts Owner to choose a photo

>2. Owner chooses a Photo

>3. System uploads Photo

>4. Owner confirms and saves Item Details

>_Exceptions:_ 

>3.If User's chosen Photo is too large

>3.1 System displays a warning

>3.2 System returns to Step 2

>_Qualities:_ 

>_Constraints:_ Photographs much be under 65536 bytes in size

>_Includes:_

>_Extends:_

>_Related Artifacts:_ US06.01.01, US06.02.01, US06.04.01

>_Notes:_

>_Open Issues:_

***

>**DeletePhotographOfItem**

>_Participating Actors:_ Owner

>_Goal:_ Owner deletes a photograph from their item

>_Trigger:_ Owner edits Details on Item

>_Precondition:_ Owner has uploaded a Photograph of the Item

>_Postcondition:_ On success, a Photograph is deleted from Item Details

>_Basic Flow:_ 

>1. System prompts Owner to confirm deletion of Photo

>2. Owner confirms deletion

>3. System removes Photo from Item Details

>_Exceptions:_ 

>_Qualities:_ 

>_Constraints:_

>_Includes:_

>_Extends:_

>_Related Artifacts:_ US06.01.01, US06.02.01, US06.04.01

>_Notes:_

>_Open Issues:_

***

### Offline Behaviour

### Configuration