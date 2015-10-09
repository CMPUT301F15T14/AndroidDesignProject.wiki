``[From eclass](https://eclass.srv.ualberta.ca/mod/page/view.php?id=1646330) 

---
[Inventory](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#inventory)

[Friends](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#friends)

[Browse Search Inventories of Friends](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#browse-search-inventories-of-friends)

[Trade With Friends](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#trade-with-friends)

[Photographs of Items](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#photographs-of-items)

[Offline Behaviour](https://github.com/CMPUT301F15T14/AndroidDesignProject/wiki/Requirements-Specification#offline-behaviour)

---
## Inventory

**Andy does:**

US01.01.01

As an owner, I want to remove, edit, or add an item to my inventory that I want to share. It will have a name, quantity, quality, category, if I want to share it with others, and comments.

Task:  In the item list activity, there is a button named Share and after click this button, we can share the items which clicked. The item list should includes the details for items, like quantity, quality, name, and category. And there is another button named Edit, click Edit button and open a dialog or new activity to choose one of remove, edit or add this item which in this list to my inventory.

Test:
```Java    
    public class InventoryTest extends ActivityInstrumentationTestCase2{
    public void loadItem(){
        ItemList itemList = new ItemList();
        itemList.loadFromFile();
    }
    public  void addItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.addItem(Item1);

    }
    public void removeOneItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.removeItem(Item1);
    }
    }
```
US01.02.01

As an owner, I want to view my inventory and its details

Task: Click the Inventory button and open a new activity called Inventory which include all items are added into inventory list. And the inventory list includes all items’ details. 
Test:
```Java    
    public class InventoryTest extends ActivityInstrumentationTestCase2{
       public void ViewInventory(Item testItem){
          ItemList itemlist = new ItemList();
          ItemList.loadFromFile();
       }
    }    
```
US01.03.01

As an owner, I want to view each of my inventory items.

Task: In inventory list, each item can be clicked and open a new activity named ItemViewDetails. In this activity, item which be selected should show the details like quality, quantity, name and category.

Test: 
```Java 
    public class InventoryTest extends ActivityInstrumentationTestCase2{
       public void ViewEachItem(){
          Item item1 = new Item();
          ItemList itemList = new ItemList();
          itemList.addItem(item1);
          itemList.saveInFile();
        
          itemList.loadFromFile(item1);
        
      }
    }
```

US01.03.01 (repeated on page too..same number but different case)

As an owner, not every item in my inventory will be shared or listed. Items that are not to publicly shared will not be. As an owner, I might use them for trades.

Task: The share list is different with inventory list, because items may list in inventory but not use for share or some items even not list in inventory list. For this user case,I think we may need at least 4 classes for store those items. 1. InventoryList, 2. ShareList, 3.ItemList, 4.TradeList(a little bit confuse about this user case, need to discuss with team members)

```Java
    public void ItemStatus(){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.loadFromfile();
        item1 = itemList(Integer (i));
        item1.status = "non-shareable";
    }
```    


US01.04.01

As an owner, I want to edit and modify inventory items.

Task: In inventory activity, button Edit is for edit items, like change quantity, quality and category. After edit, it will prompt a dialog to warn that we should save it. The dialog includes 2 button, 1. Save, 2. Cancel. If I hit Cancel, the edit should not change anything and dialog cancel.

Test:
```Java
    public  void addOneItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.addItem(Item1);

    }
    public void removeOneItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.removeItem(Item1);
    }

    public void ViewEachItem(){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.addItem(item1);
        itemList.saveInFile();

        itemList.loadFromFile(item1);

    }
```    


**Michael does:**

US01.05.01
As an owner, I want to delete inventory items.
Task: In the itemList activity, there is a "Edit" button. By clicking the "Edit" button, user can choose what items he wants to discard from the inventory.
```Java
public class InventoryTest extends ActivityInstrumentationTestCase2{
	public void loadItem(){
		ItemList itemList = new ItemList();
		itemList.loadFromFile();
    }
	public  void addItem(ItemList Item){
		Item item1 = new Item();
		ItemList itemList = new ItemList();
		itemList.addItem(Item1);

    }
	public void removeOneItem(ItemList Item){
		Item item1 = new Item();
		ItemList itemList = new ItemList();
		itemList.removeItem(Item1);
		assertNull(itemList.Item1);
    }
}
```


US01.06.01

As an owner, I want the category for an item to be one of 10 relevant categories for <THINGS>.

Task: In inventory activity, add an attribute called "category". Whenever user add a new item, it will ask the user to fill in the "category" option by choosing one option from the menu. Also a function called ViewByCategory need to be implemented.

Test:
```Java
public class InventoryTest extends ActivityInstrumentationTestCase2{

    public void AddCategoryforItem(){
        Item item1= new Item();
        ItemList itemList=new ItemList();
        itemList.addItem(item1);
        itemList.addCategory(item1,"category name");
        assertEquals(item1.category,"category name");
    }
}
```

US01.07.01

As an owner, I want to be able to create a wish list for my inventory.

Task: Create a new activity called mywishlist. The implementation will be almost identical to class inventory. 

Testing:
```Java
public class InventoryTest extends ActivityInstrumentationTestCase2{

    public void wishListTest(){
        Item item1= new Item();
        ItemList wishList=new ItemList();
        wishList.addItem(item1);
        assertTrue(wishList.contain(item1));
    }
}
```

## Friends

US02.01.01

As an owner, I want to add friends.

Task: An owner can search friends by his username and send him/ her friend request. If his friend approved the request, the owner will be added to his friend's friend list. 

Testing:
```Java
public class FriendTest extends ActivityInstrumentationTestCase2{

    public void addFriendTest(){
        User user1=User();
        User user2=User();

        user1.addFriend(user2);
        user2.acceptInvitation(user1);
        assertTrue(user1.isFriend(user1));
        assertTrue(user2.isFriend(user1));
    }
}
```

US02.02.01

As an owner, I want to block unwanted followers.

Task: An owner can block unwanted friend request by adding them to a block list. As a result, the blocked user cannot view the info of the owner, or sending him/her friend request.

Testing:
```Java
public class FriendTest extends ActivityInstrumentationTestCase2{

    public void blockTest(){
        User user1=User();
        User user2=User();

        user1.blockFriend(user2);
        assertFalse(user1.isFriend(user1));
        assertFalse(user2.isFriend(user1));
        assertNull(user2.viewProfile(user1));
    }
}
```

**Brigitte does:**

US02.03.01

As an owner, I want to remove friends

Task: An owner can remove his friends when he wants to. A dialog should pop up to reconfirm that he is removing the one he wants to.

|||
|----:|-----|
|Use Case Name|Remove Friends|	
|User Stories|US02.03.01|
|Participating Actors|Owner|
|Goal|Remove friends from friend list.|
|Trigger|Remove Friend button|	
|Precondition|Owner logged on|	
|Postcondition|Owner removed his friend from his friend list.|
|Basic Flow|
1|Owner presses Remove friend button.|
2|A pop up message appear for confirmation upon removal.|
3|Owner confirm the removal.|
4|Owner removes a friend successfully.|

```Java
public class RemoveFriend extends ActivityInstrumentationTestCase2 {
	public void testRemoveFriends() {
		Friend friend = new Friend();
		friend.removeFriend();
		assertNull(friend);
	}
}
```

US02.04.01

As an owner or borrower, I will have a profile where by my contact information and city are recorded.

Task: A page for owner or borrower to complete their contact information and city. Then save their information.

|||
|----:|-----|
|Use Case Name|Add Profile|	
|User Stories|US02.04.01|
|Participating Actors|Owner|
|Goal|Add his contact information and city.|
|Trigger|Add Profile Button|	
|Precondition|Owner logged on, he has friends in his friend list.|	
|Postcondition|Owner adds his contact information and city.|
|Basic Flow|
1|Owner presses Add Profile button.|
2|Owner enters the add profile page.|
3|Owner adds his contact information and city.|
4|Owner add his profile successfully.|

```Java
public class AddProfile extends ActivityInstrumentationTestCase2 {
	public void testAddFriends() {
		Profile profile = new Profile();
		profile.addProfile("test");
		assertProfile("test", profile);
	}
}
```

US02.05.01

As an owner or borrower, I will be able to view the profile of anyone I know of including friends.

Task: A page to view one's profile, if two of them are friends. Not know if two of them are not friend but they knew each other counts?

|||
|----:|-----|
|Use Case Name|View Profile|	
|User Stories|US02.05.01|
|Participating Actors|Owner or borrower|
|Goal|View someone's profile.|
|Trigger|Long click on owner or borrower|	
|Precondition|Owner or borrower logged on, owner or borrower has profile.|	
|Postcondition|Device shows someone's profile on the screen.|
|Basic Flow|
1|Owner or borrower long clicks someone.|
2|Device shows someone's profile on the screen.|

```Java
public class GetFriendProfile extends ActivityInstrumentationTestCase2 {
	public void testGetFriendProfile() {
		Friend friend = new Friend();
		friend.addFriend("test");
		friend.addProfile("Hi");
		friend.getFriendProfile("test");
		assertEquals("Hi",friend.getFriendProfile("test"));
	}
}
```

## Browse Search Inventories of Friends

US03.01.01

As an borrower, I want to search the inventories of my friends.

Task: A page for filtering inventories from all friends.

|||
|----:|-----|
|Use Case Name|Search Inventories|	
|User Stories|US03.01.01|
|Participating Actors|Borrower|
|Goal|Search for inventories.|
|Trigger|Search button|	
|Precondition|Borrower logged on|	
|Postcondition|Device shows search results on the screen.|
|Basic Flow|
1|Borrower clicks Search button.|
2|Borrower enter Search Page.|
3|Borrower types in searching criteria.|
4|Search results displayed on the screen.|

```Java
public class SearchInventory extends ActivityInstrumentationTestCase2 {
	public void testSearchInventory() {
		InventoryList inventoryList = new InventoryList();
		Inventory inventory = new Inventory();
		inventoryList.addInventory("test");
		assertEquals(inventoryList[0], "test");
	}
}
```

US03.01.02

As an borrower, I want to search/browse the inventories of my friends by category.

Task: An option for filtering inventories from all friends by category.

|||
|----:|-----|
|Use Case Name|Search Inventories By Category|	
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

```Java
public class SearchByCategory extends ActivityInstrumentationTestCase2 {
	public void testSearchByCategory() {
		InventoryList inventoryList = new InventoryList();
		Inventory inventory = new Inventory();
		inventoryList.addInventoryCategory("test");
		assertEquals(inventoryList[0], "test");
	}
}
```

**Aaron does:**

US03.01.03

As an borrower, I want to search/browse the inventories of my friends by textual query.

Task: Enter an item into the search friends’ inventories field and return a comprehensive list of all the friends who have the item that was searched.

|||
|----:|-----|
|Use Case| TextualSearchOfInventories|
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

```Java
public class SearchItemsOfFriends extends ActivityInstrumentationTestCase2 {
    public void testSearchItemsOfFriends() {
        // Item to search for
        Item searchItem = new Item();

        // User objects
        User u = new User();
        User u1 = new User();

        // Adding item to user inventory
        u.addItem(searchItem);
        u1.addItem(searchItem);

        // user searching
        User searching = new User();
	
        // user search for item searchitem, returns list of users who have item in their inventory
        assertTrue(searching.searchForItem(searchItem), {u, u1});
    }
}
```
US03.02.01

As an owner, any of my publicly shared items will be browseable / searchable by my friends.

Task: When a user searches for item belonging to friends, it returns only the results that are flagged as publicly shared items.

|||
|----:|-----|
|Use Case| PublicSearchOfSharedItems.|
|User Story|US03.02.01|
|Participating Actors|Owner.|
|Goal| Search for inventory items that are publicly shared.|
|Trigger|Press friend's inventory button|
|Precondition| Borrower logged on.|
|Postcondition| On success, show a view displaying the publicly shared items that match the search field.|
|Basic Flow| 
1.|Borrower clicks search friends' inventories.|
2.|Dialog appears, borrower enters the item in the text field.|
3.|Borrower clicks the search button.|
4.|View shows up with friend's name, and information about the item searched.|

```Java
public class SearchPubliclySharedItemsOfFriends extends ActivityInstrumentationTestCase2 {
    public void testSearchPubliclySharedItemsOfFriends() {
        // public user items
        Inventory i = new Inventory();

        // item objects
        Item item1 = new Item();
        Item Item2 = new Item();

        //User objects
        User u = new User();
        User u1 = new User();

        // add item to inventory
        i.add(item1, u);
        i.add(item2, u1);

        // user searching
        User searching = new User();

        // Tests
        assertTrue(searching.items(u), item1);
        assertTrue(searching.items(u1), item2);		
    }
}

```
## Trade with Friends

US04.01.01

As an borrower, I want to offer a trade with a friend. A trade will consist of an item from the owner's inventory and 0 or more items from the borrower's inventory.

Task: Borrower offers a trade to one of their friends.  The trade includes the item the borrower wants, plus what the borrower is offering up in the trade. 

|||
|----:|-----|
|Use Case| TradeOffer.|
|User Story|US04.01.01|
|Participating Actors|Borrower.|
|Goal| Offer a trade to one of the borrower's friends. This includes information about the friend, the item wanted, and the item offered in exchange|
|Trigger|Press trade button|
|Precondition| Borrower logged on.|
|Postcondition| On success, show a view confirming the trade is now pending.|
|Basic Flow| 
1.|Borrower clicks friends button.|
2.|Then chooses a friend to offer a trade.|
3.|Dialog shows up with text fields for item wanted, and item(s) offered in the trade.|
4.|User clicks "make trade".|
5.|Trade shows up in the "trades pending" panel|

```Java
public class MakeTradeWithFriend extends ActivityInstrumentationTestCase2 {
    public void testMakeTradeWithFriend() {
        // item objects
        Item item1 = new Item();
        Item Item2 = new Item();

        //User objects
        User u = new User();
        User u1 = new User();

        //inventory object
        Inventory i = new Inventory();
        
        // add item to inventory
        i.add(item1, u);
        i.add(item2, u1);

        Trade trade = new Trade();
        trade.addItem(item1);
        trade.addItem(item2);

        assertTrue(trade.set(), true);
    }
}

```

US04.02.01

As an owner, when a borrower offers a trade I will be notified of the trade.

Task: When a borrower clicks the “make trade” button (assuming it’s a valid trade), a notification is sent to the owner informing them of the pending trade. 

|||
|----:|-----|
|Use Case| NotificationOfTrade.|
|User Story|US04.02.01|
|Participating Actors|Owner/Borrower.|
|Goal| When a successful trade has been set, a notification is sent to the owner.|
|Trigger|Press trade button|
|Precondition| Borrower logged on.|
|Postcondition| Notification panel is updated. |
|Basic Flow| 
1.|Borrower clicks "make trade"|
2.|Notification is sent to the owner.|

```Java
public class NotificationOfTrade extends ActivityInstrumentationTestCase2 {
    public void testNotificationOfTrade() {
        // item objects
        Item item1 = new Item();
        Item Item2 = new Item();

        //User objects
        User u = new User();
        User u1 = new User();

        //inventory object
        Inventory i = new Inventory();

        // add item to inventory
        i.add(item1, u);
        i.add(item2, u1);

        Trade trade = new Trade();
        trade.addItem(item1);
        trade.addItem(item2);

        trade.set();
        assertTrue(trade.sendNotificationOfTrade(), true);
    }
}
```
US04.03.01

As an owner, I can accept or decline a trade.

Task: To have the ability to accept or decline a trade that has been offered.

|||
|----:|-----|
|Use Case| OwnerAcceptOrDenyTrade.|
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

```Java
public class AcceptDeny extends ActivityInstrumentationTestCase2 {
    public void testAcceptDeny() {
	// item objects
	Item item1 = new Item();
	Item Item2 = new Item();

	//User objects
	User u = new User();
	User u1 = new User();

	//inventory object
	Inventory i = new Inventory();

	// add item to inventory
	i.add(item1, u);
	i.add(item2, u1);

	Trade trade = new Trade();
	trade.addItem(item1);
	trade.addItem(item2);

	trade.set();
	
	assertTrue(u.accept(), true);

	trade.unset();

	assertTrue(u.deny(), true);
    }
}
```
**Ryan does:**

US04.04.01

As an owner, upon declining a trade I can offer a counter trade initialized with the items of the declined trade.

<u>Task:</u>
A dialogue or similar, asking whether user wants to offer a counter trade or not.
If so then a view showing the counter trade should emerge: showing all the declined-trade items in the view.
*Concern: Not yet testing if current user is owner or not.

| Use Cases             | Descriptions                                                                                                      |
|----------------------:|-------------------------------------------------------------------------------------------------------------------|
| US04.04.01            | As an owner, upon declining a trade I can offer a counter trade initialized with the items of the declined trade. |
| Use Case Name:        | CounterTrade                                                                                                      |
| Participating Actors: | Owner                                                                                                             |
| Goal:                 | Offering a counter trade.                                                                                         |
| Trigger:              | Declining a trade.                                                                                                |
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

<u>Test:</u>
``` Java
public class CounterOfferTest extends ActivityInstrumentationTestCase2 {
	public void testOfferCounterTrade() {
        // Setting up items to trade
        Item item1 = new Item();
        Item item2 = new Item();

        // Creating some trades
        Trade yesCounter = new Trade();

        // Adding items to the trade
        yesCounter.addItem(item1);
        yesCounter.addItem(item2);

        // The trade has been declined and user chose to offer counter trade.
        Trade counterTrade = yesCounter.offerCounterTrade();

        ArrayList<Item> itemsCounter = counterTrade.getItems();
        assertTrue(itemsCounter.contains(item1));
        assertTrue(itemsCounter.contains(item2));
    }
}
```
US04.05.01

As a borrower or owner, when composing a trade or counter-trade I can edit the trade.

<u>Task:</u>
On the composing screen you have the list of items or spots indicating that items can go there, and you can add or remove items in this trade.

| Use Cases             | Descriptions                                                                                  |
|----------------------:|-----------------------------------------------------------------------------------------------|
| US04.05.01            | As a borrower or owner, when composing a trade or counter-trade I can edit the trade.         |
| Use Case Name:        | EditTrade                                                                                     |
| Participating Actors: | Borrower, Owner                                                                               |
| Goal:                 | Editing the trade or counter-trade                                                            |
| Trigger:              | Owner or Borrower composes a trade or counter-trade                                           |
| Precondition:         |                                                                                               |
| Postcondition:        | On success, the composed trade or counter-trade has been edited.                              |
| Basic Flow:           |                                                                                               |
| 1                     | Owner or Borrower creates a trade or counter-trade                                            |
| 2                     | System displays a trade or counter-trade that has editable content.                           |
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
| Related Artifacts:    | US04.06.01                                                                                    |
| Notes:                | Confirm with customer if editing means the ability of adding and removing items to the trade. |
| Open Issues:          |                                                                                               |

<u>Test:</u>
``` Java
public class EditTradeTest extends ActivityInstrumentationTestCase2 {
	public void testEditTrade() {
		Trade trade= new Trade();
		Item item1 = new Item();
		Item item2 = new Item();

		trade.addItem(item1);
		trade.addItem(item2);

		ArrayList<Item> itemsCounter0 = trade.getItemsTrading();
		assertEquals(Boolean.TRUE, itemsCounter0.contains(item1));
		assertEquals(Boolean.TRUE, itemsCounter0.contains(item2));

		trade.removeItem(item1);

		ArrayList<Item> itemsCounter1 = trade.getItemsTrading();
		assertEquals(Boolean.FALSE, itemsCounter1.contains(item1));
		assertEquals(Boolean.TRUE, itemsCounter1.contains(item2));

		trade.clearAllItems();
		ArrayList<Item> itemsCounter2 = trade.getItemsTrading();
		assertEquals(0, itemsCounter2.size());
	}
}
```
US04.06.01

As a borrower, when composing a trade or counter-trade I can delete the trade

<u>Task:</u>
On the composing screen you have an option to delete this trade.

| Use Cases             | Descriptions                                                                     |
|----------------------:|----------------------------------------------------------------------------------|
| US04.06.01            | As a borrower, when composing a trade or counter-trade I can delete the trade    |
| Use Case Name:        | RemoveTrade                                                                      |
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

<u>Test:</u>
``` Java 
public class DeleteTradeTest extends ActivityInstrumentationTestCase2 {
	public void testDeleteTrade() {
		Trade trade = new Trade();
		trade.deleteTrade();
		assertNull(trade);
	}
}
```
US04.07.01

As an owner, if I accept a trade both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.

<u>Task:</u>
When the owner pressed accept, a view appears and should ask the owner to put comment in how to continue on with the trade. And another button to send off the email.

| Use Cases             | Descriptions                                                                     |
|----------------------:|----------------------------------------------------------------------------------|
| US04.07.01            | As an owner, if I accept a trade both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade. |
| Use Case Name:        | AcceptTrade                                                                                                                                                                       |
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

<u>Test:</u>
``` Java
public class AcceptTradeTest extends ActivityInstrumentationTestCase2 {
	public void testAcceptTrade() {
        String comment = "Meet me tmrw in that dark alley @ 2300 sharp.";
        String itemInfo = "P.T.";
        String ownerName = "Konami";
        User owner= new User();
        owner.setName = ownerName;

        Trade trade = new Trade();
        trade.setOwner(owner);

        Item item = new Item();
        item.setInfo(itemInfo);

        trade.addItem(item);
        trade.acceptTrade();
        trade.setComments(comment);
        
        String message = trade.getTradeInfo(trade);
        assertEquals(true, message.contains(ownerName));
        assertEquals(true, message.contains(itemInfo));
        assertEquals(true, message.contains(comment));
        
        trade.sendEmail();
    }
}
```
US04.08.01


| Use Cases             | Descriptions                                                                     |
|----------------------:|----------------------------------------------------------------------------------|
| US04.08.01            | As an owner or borrower, I can browse all past and current trades involving me.     |
| Use Case Name:        | BrowseAllTrades                                                                     |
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

<u>Test:</u>
``` Java
public class BrowseAllTradesTest extends ActivityInstrumentationTestCase2 {
    public void testBrowseAllTrades() {
        User owner = new User();
        Trade trade1 = new Trade();
        Trade trade2 = new Trade();

        trade1.setOwner(owner);
        trade2.setBorrower(owner);

        ArrayList<Trades> allTrades = owner.getAllTrades();
        assertEquals(2, allTrades.size());
    }
}
```

**Suzanne does:**

US04.09.01

As an owner or borrower, I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.

Task: Have a 'Trades' option to view past and ongoing trades. This view should include trades where the user was on either side, possibly with some distinction between the two in the view.

Test:

    public class TradeListTest() {
        public void tradeViewTest() {
            User user = new User();
            User otheruser = new User();
            TradeList tradeList = new TradeList();
            Trade trade1 = new Trade(user, otheruser,);
            Trade trade2 = new Trade(otheruser, user);
            tradeList.add(trade1);
            tradeList.add(trade2);
            ArrayList<Trade> = tradeList.get(user);
            assertEquals(ArrayList.length(), 2);
        }
    }

## Photographs of Items

US06.01.01

As a claimant, I want to optionally attach photographs of items to the item. Photos are optional for items.

Task: When creating an item and when viewing its details from inventory, there is a field where the user can attach a photo from supported file types. This field does not need to be filled to create or edit an item.

Tests:
Tests: test for method to return an exception if a non-supported file type is entered

    public class ItemTest {
        public void photoDetailTest() {
            Photo photo = new Photo();
            BufferedImage wrongtype = new BufferedImage(wrongtype);
            try {
                photo.add(wrongtype);
                fail("Exception wasn't thrown");
	    } catch (IIO Exception wrongimagetype) {
            } 
        }
    }

US06.02.01

As an owner, I want to view any attached photograph for an item.

Task: When creating an item or viewing its details in inventory, load and display an attached image if present and potentially load a default blank or no image otherwise.

Tests: test that an image is loaded, specifically the user-uploaded image if there is one and a default otherwise.
    
    public class PhotoTest {
        public void loadTest() {
            Photo photo = new Photo();
            BufferedImage load1 = photo.get();
            assertEquals(load1, default);
            BufferedImage image = new BufferedImage(input);
            photo.add(image);
            assertEquals(photo.get(), image);
        }
    }

US06.03.01

As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.

Task: When viewing an item's details, allow an option to deleted the attached photograph. This should reset the photo to default.

Test: test that the deleted image has returned to default

    public class PhotoTest {
        public void deleteTest() {
            Photo photo = new Photo();
            BufferedImage image = new BufferedImage(image);
            photo.add(image);
            photo.delete();
            assertEquals(photo.get(), default);
        }
    }

US06.04.01

As a sysadmin, I want each receipt image file to be under 65536 bytes in size.

Task: When a user adds an image, run a check that its size is below 65536. Else ask the user to upload a smaller image.

Test: throw an exception if the image is too large

    import java.lang.instrument.Instrumentation;
    public class PhotoTest {
        public void sizeTest() {
            Photo photo = new Photo();
            BufferedImage image = new BufferedImage(oversizedinput);
            try {
                photo.add(image);
                fail("Added despite oversized");
            } catch (ImageTooLargeException custom) {
            }
        }
    }

**Joel does:**

US06.04.01 (same number, different case)

As a borrower, I want to enable or disable photograph downloads.

Task: Need a settings activity that encapsulates all user options, accessible from the home screen. A toggle control allows the user enable and disable photograph downloads.

Tests:

    public class ConfigurationTest {
        public void SetPhotoDownloadTest() {
            Configuration config = new Configuration();
            config.setDownloadPhotos(Boolean.FALSE);
            assertEquals(config.getDownloadPhotos, Boolean.FALSE);
            // TODO - need to test whether photos get downloaded
            // will depend on how UI and other classes are implemented
        }
    }

## Offline Behaviour

US09.01.01

As an owner, I want to make inventory items while offline, and push application and expense information online once I get connectivity.

Task: App functionality will remain when offline. If the user attempts to post an inventory item when the connection is down. The activity for creating/editing each inventory item should have a "publish" button that pushes information to the web. Any information that is not "published" will still be stored locally, and the user may return to an item and publish it at any time.

Tests:

US09.02.01

As a borrower, I want to make trades while offline, and push application and expense information online once I get connectivity.

Task: This feature is only possible for items listed by friends, as the information is cached for offline use (see below). If the user attempts to offer a trade while offline, the application and expense information will be stored temporarily (to a file if needed). The app will need to check for connectivity periodically and push this information when it becomes available.

Tests:

US09.03.01

As a borrower, I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.

Task: When the user requests inventory information from a friend, it will be stored in a cache. Each item will also be stored with the last time it was updated (this will save time downloading picture information even when online). The user should have access to their friends list. When offline, this will provide access to friends' profiles the cached inventory information.

Tests: 

US10.01.01

As a user, I should be to specify if I download images or not.

Task: This is described in US06.04.01. 

Tests:

**Extra case**

US10.02.01

Task: The settings menu will also allow the user to configure profile information including username, contact information and city. 

Tests: 