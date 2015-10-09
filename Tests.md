WIP

## Inventory

US01.01.01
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
```Java    
    public class InventoryTest extends ActivityInstrumentationTestCase2{
       public void ViewInventory(Item testItem){
          ItemList itemlist = new ItemList();
          ItemList.loadFromFile();
       }
    }    
```

US01.03.01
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

US01.05.01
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

US01.06.01
```Java
public class InventoryTest extends ActivityInstrumentationTestCase2{

    public void rateTest(){
        Item item1= new Item();
        ItemList itemList=new ItemList();
        itemList.addItem(item1);
        itemList.rateitem(item1, 4.5);
        assertEquals(item1.rating, 4.5);
    }
}
```

US01.07.01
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

US02.03.01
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

US03.01.03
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

US04.04.01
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

US04.09.01
``` Java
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
```

## Photographs of Items

US06.01.01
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

US06.02.01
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

US06.03.01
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

US06.04.01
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

US06.04.01 (same number, different case)
``` Java
public class ConfigurationTest {
    public void SetPhotoDownloadTest() {
        Configuration config = new Configuration();
        config.setDownloadPhotos(Boolean.FALSE);
        assertEquals(config.getDownloadPhotos, Boolean.FALSE);
        // TODO - need to test whether photos get downloaded
        // will depend on how UI and other classes are implemented
    }
}
```

US09.01.01








