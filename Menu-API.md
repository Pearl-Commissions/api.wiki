Menu API only for spigot

# Classes
Here is a list of classes and methods / fields for this package

### SimpleMenuHandler
* String title()
* Map<Integet, MenuItem> itemMap()
* InventoryType inventoryType()
* int lines() -> Return the slot lines in the chest
* onOpen(SimplePearlMenu menu, Player player)

### PaginatedMenuHandler
* String title()
* List<MenuItem> allItems()
* onPageOpened(Player player, page
* Map<Integer, MenuItem> itemsPerPage()
* int[] itemsPattern() -> Return an array of slots where the page items will be placed on every page
* int linesPerPage()

### MenuItem
* click(PearlMenu menu, MenuHolder, InventoryClickEvent event, Player player, ClickType type) -> Called when a player click the item

### SimplePearlMenu
* setItem(int slot, MenuItem item)
* clear() -> Clear all items in inventory
* open(Player player)

### PaginatedPearlMenu
* List<PearlPage> getPageList() -> Get a list of all current pages
* int getPageSize()
* PearlPage open(Player player, int page) -> Open inventory page for a player, return null if not found
* PearlPage open(Player player) -> Open the first page

### AbstractItem
Abstract class that implement all methods of MenuItem and ItemCreator
### FunctionalItem (Child class of MenuItem and ItemCreator)
Same as AbstractItem but it is not abstract and an event consumer can be defined by the following method:
* setConsumer(ItemConsumer consumer)

### MovableItem
* Item that can be move in the inventory

### PearlPage
Implement every method of SimplePearlMenu
* int getPageIndex()

# Examples
## Create a simple menu
```java
public class SimpleMenuExample implements SimpleMenuHandler {
    @Override
    public String title() {
        return "§cExample Menu";
    }

    @Override
    public Map<Integer, MenuItem> itemMap() {
        Map<Integer, MenuItem> itemMap = new HashMap<>();
        itemMap.put(4,
                new FunctionalItem(XMaterial.DIAMOND)
                        .displayName("§aExample Item")
                        .setConsumer((menu, holder, event, player, type) -> player.sendMessage("§bHi !"))
        );
        return itemMap;
    }

    @Override
    public int lines() {
        return 1;
    }

    @Override
    public void onOpen(SimplePearlMenu menu, Player player) {
        player.sendMessage("§bMenu open !");
    }
}
```
### Open the menu
```java
private final SimplePearlMenu menu = PearlSpigot.getInstance().getMenuManager().createMenu(new SimpleMenuExample());
    
public void openMenu(Player player) {
    this.menu.open(player);
}
```
## Create a paginated menu
```java
public class ExamplePaginatedMenu implements PaginatedMenuHandler {

    @Override
    public String title() {
        return "Current Page: %d/%d";
    }

    @Override
    public Map<Integer, MenuItem> itemsPerPage() { // Exactly the same items will be displayed on every page
        Map<Integer, MenuItem> itemMap = PaginatedMenuHandler.super.itemsPerPage();
        itemMap.put(49, new CloseMenuItem());
        return itemMap;
    }

    @Override
    public List<MenuItem> allItems() { // All of the items will be separated in multiple pages
        List<MenuItem> items = new ArrayList<>();
        for (int i = 0; i < 1000; i++) {
            MenuItem item = new FunctionalItem(XMaterial.DIAMOND).displayName("§bItem #" + i);
            items.add(item);
        }
        return items;
    }

    public void onPageOpened(Player player, PearlPage page) {
        player.sendMessage("§cCurrent page: " + page.getPageIndex());
    }
}
```
### Open the menu
```java
private final PaginatedPearlMenu menu = PearlSpigot.getInstance().getMenuManager().createPaginatedMenu(new PaginatedMenuExample());
    
public void openMenu(Player player) {
    this.menu.open(player); // Opens the first page
    //this.menu.open(player, 5); // Opens the fifth page
}
```