1.  Demo is using local memory, and not a database;
2.  LineItem definition as presented contains both price and quantity.  Normally I would have separate classes for StoreItem and CartItem.  But since this isn't real, and doesn't connect to a database, and doesn't have more than one customer, it is implemented as defined.  
* Real system needs database
* Items in the store cannot be modified by carts, and should not be containing quantity field from the cart.
* Cart would be implemented as cookies, so that it is persistent on the client's machine without requiring accounts or login.

