# Use Cases

### Inventory

|||
|----:|-----|
|Use Case| 1.1 AddItemToInventory|
|User Story|US01.01.01|
|Participating Actors| Owner|
|Goal| Add a game to my inventory. |
|Trigger| Press "add item" from user profile edit menu. |
|Precondition:|
|Postcondition| On success, we are given an activity to add a new item to the inventory alongside relevant information.|
|Basic Flow|
1.|In profile activity, owner press the Edit button|
2.|A new screen pops up with fields for title, console, condition, photo, listed, and additional information.|
3.|When done editing, press "Create Item"|
|Exceptions|  |

|||
|----:|-----|
|Use Case| 1.2 ViewInventory|
|User Story|US01.02.01|
|Participating Actors| Owner|
|Goal| View items in inventory and items’ details|
|Trigger|Press Inventory button on home screen.|
|Precondition| |
|Postcondition| On success, new activity lists all the user's games.|
|Basic Flow| 
1.|Owner press My Inventory button.|
2.|Inventory activity lists all games owned by the user.|
|Exceptions|  |


|||
|----:|-----|
|Use Case| 1.3 ViewEachItemInInventory|
|User Story|US01.03.01|
|Participating Actors| Owner|
|Goal| View an item and its details|
|Trigger| Press an item in the inventory list|
|Precondition|  |
|Postcondition| On success, we get a new view that shows the item name, picture and any provided details.|
|Basic Flow|
1.|In inventory, owner presses an item.|
2.|Enter a new view, list details about this item. Item’s name is the view’s name.|
|Exceptions|  |


|||
|----:|-----|
|Use Case| 1.4 FlagItemAsNotListed |
|User Story|US01.03.01|
|Participating Actors| Owner|
|Goal|  In the edit screen for an item, the owner can flag it as "not listed" such that other users do not see it but it can still be used for trades.|
|Trigger| Owner click the "Not listed" checkbox in the edit screen for an item.| 
|Precondition:|
|Postcondition| On success, the flagged item is no longer visible to other users.|
|Basic Flow|
1.|User presses My Inventory on home screen.|
2.|User selects an item and presses edit.|
3.|User checks the "not listed" flag and saves changes.|
4.|That item is no longer visible to other users. |
|Exceptions|


|||
|----:|-----|
|Use Case| 1.5 EditModifyItemInInventory|
|User Story|US01.04.01|
|Participating Actors| Owner|
|Goal| Edit and modify items in my inventory.|
|Trigger| Edit button pressed item view|
|Precondition| |
|Postcondition| On success, item's details will be changed according to the edits made.|
|Basic Flow|
1.|Enter My Inventory view|
2.|User selects an item in their inventory and presses edit.|
3.|A new activity is created with fields for item details. | 
|Exceptions|      |

|||
|----:|-----|
|Use Case Name|1.6 DeleteItem| 
|User Stories|US01.05.01|
|Participating Actors|Owner|
|Goal|Delete the selected items.|
|Trigger|Edit Button in Inventory activity| 
|Precondition|Owner logged on; Item in the inventory list.| 
|Postcondition|On success, the item will be deleted.|
|Basic Flow|
1.|In Inventory activity, owner press the Edit button.|
2.|Owner click the item he wish to delete.|
3.|Owner pressing "Delete" button.|
4.|Followed by a prompt asking the owner if he wants to delete the item.|
5.|User press "Yes" button.|
|Exceptions||


|||
|----:|-----|
|Use Case Name|1.7 AddCategory| 
|User Stories|US01.05.01|
|Participating Actors|Owner|
|Goal|Name the category of items which is in Inventory list.|
|Trigger|Edit Button in Inventory activity| 
|Precondition|Owner logged on; Item in the inventory list.| 
|Postcondition|On success, the item changed category.|
|Basic Flow|
1.|In Inventory activity, owner press the Edit button.|
2.|In the category column, pops up a number of category names.|
3.|Owner confirm by pressing "Finish" button.|
|Exceptions|Owner did not choose any option from the list. System will name it as "unknown" by default.|





### Friends

|||
|----:|-----|
|Use Case Name|2.9 TrackFriend| 
|User Stories|US02.01.01|
|Participating Actors|Owner|
|Goal|Track selected friend for owner.|
|Trigger|Long click on owner or borrower| 
|Precondition|Owner logged on; selected user logged on| 
|Postcondition|On success, the owner will see the location of selected user.|
|Basic Flow|
1.|Owner click a user from his friendlist.|
2.|Owner click "Find my friend" button.|
3.|Owner will be navigated a google map page. A pin will be marked as user's location.|
|Exceptions||

|||
|----:|-----|
|Use Case Name|2.1 AddFriend| 
|User Stories|US02.02.01|
|Participating Actors|All Users|
|Goal|Owner can view info of other users and add them to his friend list.|
|Trigger|"Search" action bar| 
|Precondition|Owner logged on| 
|Postcondition|On success, the owner will be added into the friend list of another user|
|Basic Flow|
1.|User views a publicly listed item, and presses their username from the "owned by" detail.|
2.|Under profile, "add friend" is pressed.|
3.|User is added to friends list.|
|Exceptions||

|||
|----:|-----|
|Use Case Name|2.3 RemoveFriends|	
|User Stories|US02.03.01|
|Participating Actors|Owner|
|Goal|Remove friends from friend list.|
|Trigger|Press the "minus" button next to a user's name in the friends list.|	
|Precondition|Owner logged on|	
|Postcondition|On success, the friend is removed. |
|Basic Flow|
1|User views friends list.|
2|User presses the minus button next to friends name.|
3|A prompt asks for confirmatin|
4|Owner removes a friend successfully.||

|||
|----:|-----|
|Use Case Name|2.4 EditProfile|	
|User Stories|US02.04.01|
|Participating Actors|All Users|
|Goal|Add contact information and city.|
|Trigger|Edit selected in the My Profile view.|	
|Precondition|Owner logged on.|	
|Postcondition|On success, contact information and city are updated.|
|Basic Flow|
1|User presses My Profile button.|
2|User is presented with his profile and presses edit.|
3|User adds his contact information and city.|
4|User presses save.|

|||
|----:|-----|
|Use Case Name|2.5 View Profile|	
|User Stories|US02.05.01|
|Participating Actors|Owner or borrower|
|Goal|View someone's profile.|
|Trigger|Pressing the user's name under the view for an item.|	
|Precondition| |	
|Postcondition|The given profile is displayed.|
|Basic Flow|
1|User selects a publicly listed item.|
2|The user name is pressed under owner.|
3|The selected user's profile is displayed.||


### Browse Search Inventories of Friends

|||
|----:|-----|
|Use Case| 2.6 TextualSearchOfInventories|
|User Story|US03.01.03|
|Participating Actors| Borrower.|
|Goal| Search inventories of all friends. Return to a view of all the items that match, including the names of the owner and the item searched.|
|Trigger|Press friend's inventory button|
|Precondition| Borrower logged on.|
|Postcondition| On success, show a view of the items that match the search.|
|Basic Flow| 
1.|Borrower clicks search friends' inventories.|
2.|Dialog appears, borrower enters the item in the text field.|
3.|Borrower clicks the search button.|
4.|View shows up with friend's name, and information about the item searched.|

|||
|----:|-----|
|Use Case| 2.7 PublicSearchOfSharedItems.|
|User Story|US03.02.01|
|Participating Actors|All Users|
|Goal| Search for inventory items that are publicly shared.|
|Trigger|Press search in the search query activit.|
|Precondition| Borrower logged on.|
|Postcondition| On success, show a view displaying the publicly shared items that match the search field.|
|Basic Flow| 
1.|Borrower clicks search from home menu.|
2.|Dialog appears, borrower enters the search information.|
3.|Borrower clicks the search button.|
4.|View shows up with matching items.|

|||
|----:|-----|
|Use Case Name|2.8 SearchInventoriesByCategory|	
|User Stories|US03.01.02|
|Related User Stories|US03.01.01|
|Participating Actors|Borrower|
|Goal|Search for inventories by category.|
|Trigger|Search button|	
|Precondition|Borrower logged on|	
|Postcondition|Device shows search results on the screen.|
|Basic Flow|
1|Borrower clicks Search button.|
2|Borrower enter Search Page.|
3|Borrower search according to category.|
4|Search results displayed on the screen.|



### Trade with Friends

|||
|----:|-----|
|Use Case| 3.1 TradeOffer.|
|User Story|US04.01.01|
|Participating Actors|Borrower.|
|Goal| Offer a trade to one of the borrower's friends. This includes information about the friend, the item wanted, and the item offered in exchange|
|Trigger|Press trade button|
|Precondition| Borrower logged on.|
|Postcondition| On success, show a view confirming the trade is now pending.|
|Basic Flow| 
1.|User opens an item they want to trade for.|
2.|User selects "offer trade"|
3.|Dialog shows up with text fields for item(s) offered in the trade.|
4.|User clicks "make trade".|
5.|Trade shows up in the "trades pending" panel|


|||
|----:|-----|
|Use Case| 3.2 NotificationOfTrade.|
|User Story|US04.02.01|
|Participating Actors|Owner/Borrower.|
|Goal| When a successful trade has been set, a notification is sent to the owner.|
|Trigger|Another user offers me a trade.|
|Precondition| Borrower logged on.|
|Postcondition| Notification panel is updated. |
|Basic Flow| 
1.|Borrower clicks "make trade"|
2.|Notification is sent to the owner.|


|||
|----:|-----|
|Use Case| 3.3 OwnerAcceptOrDenyTrade.|
|User Story|US04.03.01|
|Participating Actors|Owner.|
|Goal| When a notification has been sent, the owner can accept or deny the request for trade.|
|Trigger|Press accept of deny button|
|Precondition| Owner logged on.|
|Postcondition| Trade is moved from pending trades view./list |
|Basic Flow| 
1.|Owner checks notification.|
2.|Owner accepts or denies the request for trade.|
3.|Trades pending view is then updated.|


|||
|----------------------:|-------------------------------------------------------------------------------------------------------------------|
| User Story            | US04.04.01|
| Use Case Name:        | 3.4 CounterTrade                                                                                                      |
| Participating Actors: | Owner                                                                                                             |
| Goal:                 | Offering a counter trade.                                                                                         |
| Trigger:              | User selects "counter" under trade notification.                                                                                                |
| Precondition:         | Owner has a pending trade.                                                                                        |
| Postcondition:        | On success, owner creates a counter trade.                                                                        |
| Basic Flow:           |                                                                                                                   |
| 1                     | User Declined trade                                                                                               |
| 2                     | System prompts if user wants to offer a counter trade                                                             |
| 3                     | User accepts to make a counter offer.                                                                             |
| 4                     | System presents the counter trade screen.                                                                         |
| Exceptions:           |                                                                                                                   |
| 3                     | User declines to make a counter offer.                                                                            |
| Qualities:            | Initialized with the items of the declined trade.                                                                 |
| Constraints:          |                                                                                                                   |
| Includes:             |                                                                                                                   |
| Extends:              |                                                                                                                   |
| Related Artifacts:    | US04.03.01                                                                                                        |
| Notes:                |                                                                                                                   |
| Open Issues:          |                                                                                                                   |


|||
|----------------------:|-----------------------------------------------------------------------------------------------|
| User Story            | US04.05.01            |
| Use Case Name:        | 3.5 EditTrade                                                                                     |
| Participating Actors: | Borrower, Owner                                                                               |
| Goal:                 | Editing the trade or counter-trade                                                            |
| Trigger:              | Owner or Borrower composes a trade or counter-trade                                           |
| Precondition:         |                                                                                               |
| Postcondition:        | On success, the composed trade or counter-trade has been edited.                              |
| Basic Flow:           |                                                                                               |
| 1                     | Owner or Borrower creates a trade or counter-trade                                            |
| 2                     | System displays pending trades.                           |
| 3                     | Owner or Borrower edits  the trade's details                                                  |
| 4                     | The trade has been edited and contains the new information.                                   |
| Exceptions:           |                                                                                               |
| 4                     | The Owner or Borrower cancels editing.                                                        |
| 4.1                   | System prompts to confirm if it should be canceled.                                           |
| 4.2                   | Owner or Borrower confirms cancel.                                                            |
| 4.3                   | The trade retains it's old information                                                        |
| Qualities:            |                                                                                               |
| Constraints:          |                                                                                               |
| Includes:             |                                                                                               |
| Extends:              |                                                                                               |
| Related Artifacts:    |                                                                                    |
| Notes:                | Confirm with customer if editing means the ability of adding and removing items to the trade. |
| Open Issues:          |                                                                                               |

|||
|----------------------:|----------------------------------------------------------------------------------|
| User Story            | US04.06.01            | 
| Use Case Name:        | 3.6 RemoveTrade                                                                      |
| Participating Actors: | Borrower                                                                         |
| Goal:                 | Remove a trade or counter-trade                                                  |
| Trigger:              | Borrower chooses an options to remove the composed trade.                        |
| Precondition:         | Borrower composes a trade or counter-trade and is editing it.                    |
| Postcondition:        | On success, the trade has been deleted.                                          |
| Basic Flow:           |                                                                                  |
| 1                     | Borrower creates a trade or counter-trade                                        |
| 2                     | System displays a trade or counter-trade that has editable content.              |
| 3                     | Borrower selects the remove trade option                                         |
| 4                     | System promts to confirm with Borrower for deletion.                             |
| 5                     | Borrower confirms deletion                                                       |
| 6                     | Trade is deleted.                                                                |
| Exceptions:           |                                                                                  |
| 5                     | Borrower cancels deletion.                                                       |
| 5.1                   | System returns to displaying a trade or counter-trade that has editable content. |
| Qualities:            |                                                                                  |
| Constraints:          |                                                                                  |
| Includes:             |                                                                                  |
| Extends:              | EditTrade                                                                        |
| Related Artifacts:    | US04.05.01                                                                       |
| Notes:                |                                                                                  |
| Open Issues:          |                                                                                  |

|||
|----------------------:|----------------------------------------------------------------------------------|
| User Story            | US04.07.01            |
| Use Case Name:        | 3.7 AcceptTrade                                                                                                                                                                       |
| Participating Actors: | Owner                                                                                                                                                                             |
| Goal:                 | Both parties will be emailed with all trade and item information relevant to the trade, and owners comments.                                                                      |
| Trigger:              | The trade is accepted by the owner                                                                                                                                                |
| Precondition:         | The owner has the trade pending. And both parties' profile have an email address!                                                                                                 |
| Postcondition:        | On success, both parties are emailed with all trade and item information relevant to the trade, and owners comments.                                                              |
| Basic Flow:           |                                                                                                                                                                                   |
| 1                     | Owner accepted the trade.                                                                                                                                                         |
| 2                     | System prompts owner to add comments on how to continue on with the trade.                                                                                                        |
| 3                     | Owner enters comments                                                                                                                                                             |
| 4                     | System shows the comment and prompts to confirm if this is indeed the correct message.                                                                                            |
| 5                     | Owner confirms                                                                                                                                                                    |
| 6                     | System adds all the relevant information and the comments to the message and sends it off.                                                                                        |
| Exceptions:           |                                                                                                                                                                                   |
| 5                     | Owner unconfirms                                                                                                                                                                  |
| 5.1                   | System returns to step 2                                                                                                                                                          |
| 6                     | Owner is offline.                                                                                                                                                                 |
| 6.1                   | System stores the information and pushes it online once the owner gets connectivity.                                                                                              |
| Qualities:            |                                                                                                                                                                                   |
| Constraints:          |                                                                                                                                                                                   |
| Includes:             |                                                                                                                                                                                   |
| Extends:              |                                                                                                                                                                                   |
| Related Artifacts:    | US02.04.01, US04.03.01, US09.01.01                                                                                                                                                |
| Notes:                |                                                                                                                                                                                   |
| Open Issues:          |                                                                                                                                                                                   |


|||
|----------------------:|----------------------------------------------------------------------------------|
| User Story            | US04.08.01      |
| Use Case Name:        | 3.8 BrowseAllTrades                                                                     |
| Participating Actors: | Owner, Borrower                                                                     |
| Goal:                 | Browsing all past and current trades involving the Owner/Borrower.                  |
| Trigger:              | The option of Browse All Trades was selected                                        |
| Precondition:         |                                                                                     |
| Postcondition:        | On success, all past and current trades involving the Owner/Borrower are displayed. |
| Basic Flow:           |                                                                                     |
| 1                     | Owner/Borrower selects the option to Browse All Trades                              |
| 2                     | System displays all current and past trades involving the Owner/Borrower            |
| Exceptions:           |                                                                                     |
| 2                     | The Owner or Borrower doesn't have any current or past trades.                      |
| 2.1                   | The system displays a message that the Owner or Borrower never did any trades.      |
| Qualities:            |                                                                                     |
| Constraints:          |                                                                                     |
| Includes:             |                                                                                     |
| Extends:              |                                                                                     |
| Related Artifacts:    | US04.09.01                                                                          |
| Notes:                |                                                                                     |
| Open Issues:          |                                                                                     |


### Photographs of Items

|||
|----:|-----|
|Use Case Name|4.1 AttachPhotographToItem|
|Participating Actors|Owner|
|Goal|Owner attaches a photograph to their item|
|Trigger|Owner edits Details on item, or Creates new item and clicks the "Add Image" button|
|Precondition|Owner has a photograph saved on their device|
|Postcondition|On success, a photograph is added to item details|
|Basic Flow|
1|System opens Device's Photo Gallery and prompts Owner to choose a photo|
2|Owner chooses a Photo|
3|System uploads Photo|
4|Owner confirms and saves Item Details|
|Exceptions| 
3.|If Owner's chosen Photo is too large|
3.1|System displays a warning|
3.2|System returns to Step 2|
|Qualities|
|Constraints|Photographs much be under 65536 bytes in size|
|Includes|
|Extends|
|Related Artifacts|US06.01.01, US06.02.01, US06.04.01|
|Notes|
|Open Issues|


|||
|----:|-----|
|Use Case Name|4.2 DeletePhotographOfItem|
|Participating Actors|Owner|
|Goal|Owner deletes a photograph from their item|
|Trigger|Owner edits Details on Item|
|Precondition|Owner has uploaded a Photograph of the Item
|Postcondition|On success, a Photograph is deleted from Item Details|
|Basic Flow| 
1|System prompts Owner to confirm deletion of Photo|
2|Owner confirms deletion|
3|System removes Photo from Item Details|
|Exceptions|
|Qualities|
|Constraints|
|Includes|
|Extends|
|Related Artifacts| US06.03.01|
|Notes|
|Open Issues|

|||
|----:|-----|
|Use Case Name|4.3 EnableDisablePhotographDownloads|	
|User Stories|US06.04.01, US10.01.01|
|Participating Actors|Game Borrowers|
|Goal|Enable or disable photograph downloads.|
|Trigger|Remove Friend button|	
|Precondition| |	
|Postcondition|On success, the setting is changed such that the app will either start or stop downloading images.|
|Basic Flow|
1|Borrower clicks “settings” in the main menu.|
2|All settings for the app are presented including a toggle button listed as “Download photographs”.|
3|Pressing this button will enable/disable this setting|
4|The borrower searches the system and selects an inventory item from another user. If the setting is disable, no pictures will be downloaded or displayed. If enabled, any available pictures will be downloaded and displayed.|
|Exceptions|If the photo is cached it will be displayed as usual since it does not require a download.|

### Offline Behaviour

|||
|----:|-----|
|Use Case Name|5.1 CreateInventoryItemsOffline|	
|User Stories|US09.01.01, US09.02.01|
|Participating Actors|Game Owners|
|Goal|An owner may add a game to the inventory when offline.|
|Trigger|The user attempts to add a game to the inventory while internet connectivity is down.|	
|Precondition|Internet connectivity is not available. |	
|Postcondition|On success, the added inventory item is placed in queue to be pushed when connectivity is restored.|
|Basic Flow|
1|User enters “New menu item” from the navigation display.|
2|Information may be entered as usual.|
3|After clicking save, a notification window alerts the user that the new item will be published when connectivity is restored.|
|Exceptions| |

|||
|----:|-----|
|Use Case Name|5.2 PushChangesMadeOffline|	
|User Stories|US09.01.01, US09.02.01|
|Participating Actors|Game Owners, Game Borrowers|
|Goal|An owner may add a game to her inventory when offline and push the changes when connectivity returns. A borrower may offer a trade offline and push the changes when connectivity |
|Trigger|Online connectivity is restored.|	
|Precondition|Unpublished changes made offline exist in the queue. |	
|Postcondition|OOn success, items are pushed online.|
|Basic Flow|
1|User restores online connectivity.|
2|The unpublished data is pushed from behind the scenes.(no user intervention required).|
|Exceptions| |

|||
|----:|-----|
|Use Case Name|5.3 TradeItemsOffline|	
|User Stories|US09.01.01, US09.02.01|
|Participating Actors|Game Borrowers|
|Goal|An owner may offer trades while offline and have the expense information pushed online when connectivity is restored.  |
|Trigger|An owner attempts to make a trade while offline.|	
|Precondition|The person being traded with has their information cached. |	
|Postcondition|On success, the trade information is put onto a queue to be pushed online.|
|Basic Flow|
1|User accesses a cached profile through their friends list.|
2|The user requests a trade, indicating the expense information|
3|After clicking “Request Trade”, the trade info is placed on a queue to be pushed online.|
|Exceptions| |

|||
|----:|-----|
|Use Case Name|5.4 CacheViewedFriendsProfiles|	
|User Stories|US09.03.011|
|Participating Actors|Game Borrowers|
|Goal|When the borrower views the profile of a friend, it is cached locally so that it can be viewed offline |
|Trigger|A user browses the the inventory of someone on their friends list..|	
|Precondition|The profile of the friend being viewed has items in their inventory|	
|Postcondition|On success, the inventory items are cached locally.|
|Basic Flow|
1|A user selects “view inventory” on the profile of another user on their friends list.|
2|The inventory is saved to a file on the device.|
|Exceptions| |
### Configuration