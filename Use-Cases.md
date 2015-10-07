# Use Cases

### Inventory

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