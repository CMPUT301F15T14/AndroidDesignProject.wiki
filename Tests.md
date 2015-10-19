always WIP

## Inventory

UseCase 1.1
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

UseCase 1.2
```Java    
    public class InventoryTest extends ActivityInstrumentationTestCase2{
       public void ViewInventory(Item testItem){
          ItemList itemlist = new ItemList();
          ItemList.loadFromFile();
       }
    }    
```

UseCase 1.3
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

UseCase 1.4
```Java
    public void ItemStatus(){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.loadFromfile();
        item1 = itemList(Integer (i));
        item1.status = "non-shareable";
    }
```

Use Case 1.5 & 1.6
```Java
    public  void addOneItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.addItem(Item1);

    }
    public void removeOneItem(ItemList Item){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.removeItem(IteUS06.03.01m1);
    }

    public void ViewEachItem(){
        Item item1 = new Item();
        ItemList itemList = new ItemList();
        itemList.addItem(item1);
        itemList.saveInFile();

        itemList.loadFromFile(item1);

    }
```

Use Case 1.7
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

## Friends

Use Case 2.1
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

Use Case 2.3
```Java
public class RemoveFriend extends ActivityInstrumentationTestCase2 {
	public void testRemoveFriends() {
		Friend friend = new Friend();
		friend.removeFriend();
		assertNull(friend);
	}
}
```

Use Case 2.4
```Java
public class EditProfile extends ActivityInstrumentationTestCase2 {
	public void testEditProfile() {
		Profile profile = new Profile();
		profile.setName("aaaa");
		assertProfile("aaaa", profile);
		profile.setName("bbb");
		assertProfile("bbb", profile);
	}
}
```

Use Case 2.5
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

Use Case 2.8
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

Use Case 2.6
US03.01.03


```Java
public class SearchItemsOfFriends extends ActivityInstrumentationTestCase2 {
    public void testSearchItemsOfFriends() {
        // Item to search for
        Item searchItem = new Item();

        // text field to search for item
        EditText et = (EditText) findViewById(viewWithSearch);

        // get string from edittext object, assuming search is for searchitem
        String query = et.getText().toString();

        // User objects
        User u = new User();
        User u1 = new User();

        // Adding item to user inventory
        u.addItem(searchItem);
        u1.addItem(searchItem);

        // user searching
        User searching = new User();

        // user search for item searchitem, returns list of users who have item in their inventory
        assertTrue(searching.searchForItemByTextualQuery(query), {u, u1});
    }
}
```

Use Case 2.7
```Java
public class SearchPubliclySharedItemsOfFriends extends ActivityInstrumentationTestCase2 {
    public void testSearchPubliclySharedItemsOfFriends() {
        // public user items
        Inventory i = new Inventory();

        // grab textual query
        EditText e = (EditText) findViewById(viewWithSearch);

        // set string to the value entered in search bar
        String stringItem1 = e.getText().toString();
        String stringItem2 = e.getText().toString();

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
        assertTrue(searching.itemsByTextualQuery(stringItem1), item1);
        assertTrue(searching.itemsByTextualQuery(stringItem2), item2);      
    }
}
```

## Trade with Friends

Use Case 3.1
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

Use Case 3.2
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

Use Case 3.3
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

Use Case 3.4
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

User Case 3.5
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

Use Case 3.6
``` Java 
public class DeleteTradeTest extends ActivityInstrumentationTestCase2 {
	public void testDeleteTrade() {
		Trade trade = new Trade();
		trade.deleteTrade();
		assertNull(trade);
	}
}
```

Use Case 3.7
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

Use Case 3.8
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

## Photographs of Items

Use Case 4.1
``` Java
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
```

Use Case 4.1
``` Java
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
```

Use Case 4.2
``` Java
    public class PhotoTest {
        public void deleteTest() {
            Photo photo = new Photo();
            BufferedImage image = new BufferedImage(image);
            photo.add(image);
            photo.delete();
            assertEquals(photo.get(), default);
        }
    }
```

Use Case 4.1
``` Java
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
```

Use Case 4.3
``` Java
public class ConfigurationTest extends ActivityInstrumentationTestCase2 {
    public void SetPhotoDownloadTest() {
        Configuration config = new Configuration();
        config.setDownloadPhotos(Boolean.FALSE);
        assertEquals(config.getDownloadPhotos, Boolean.FALSE);
        // TODO - need to test whether photos get downloaded
        // will depend on how UI and other classes are implemented
    }
}
```

Use Case 5.1
``` Java
public class CreateInventoryItemsOfflineTest extends ActivityInstrumentationTestCase2 {

}
```






