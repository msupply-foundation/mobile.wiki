## Global Code Design Choices

### Coding Conventions
We follow the airbnb javascript and react style guides: https://github.com/airbnb/javascript

### Modules
We have a module for each distinct, encapsulated part of the app. Each has an index.js, containing exports for any of the classes or functions within the module that should be shared publicly outside of the module. This is a convention that Javascript sets out, and allows those classes/functions exported to be accessed simply by referring to the module name (directory name), e.g. ```import { formatStatus } from './utilities';```

The index.js of each module is also the place to put contain named constants that are used throughout the app.

We don't have any checks to assert that things deep within a module are not accessed, so we as developers need to enforce that only classes/functions/constants that are publicly exposed through the index.js are used outside of the module.

### Styling
Within each component (this includes pages), we have set up a convention that there is access to two different sets of styles, localStyles and globalStyles. We have been fairly loose (not a good thing) in how we have used the two, but a basic description of what we put in each follows.

#### Local
Local styles is a stylesheet at the bottom of a particular javascript file which specifies styles for the component in the same file. We use this stylesheet to hold on to styles that are needed by that component whether it is in the mSupply Mobile app or another app, though it may refer to globalStyles to be more specific.

#### Global
Global styles is a module (globalStyles) that contains exports for all the styling that is specific to the mSupply app as opposed to any other app. This includes colours, fonts, sizes, and specific layouts that may not be used by other apps. 

The module is broken down into subfiles representing distinct parts of the app, e.g. buttonStyles, navigationStyles, etc. Anything that needs to be available to components should be exported in the index.js of the module.

## Authentication
mSupply Mobile has two authentication phases - one to initialise the specific tablet with sync site credentials that accompany every sync request, and a second to log in a specific user.

#### Sync Authentication
![](images/first-use.png)

On the first use of a fresh app installation, a login screen is presented allowing the user (often a consultant) 
to enter the URL of the mSupply server, the sync site name, and the sync site password. These details should have already been configured on the mSupply server, so that the sync site is ready to go (see [synchronisation](#synchronisation) for how to set this up.

* When the user has entered something in all three fields, the 'connect' button becomes enabled. 
* When the user presses 'connect', the authenticateAsync utility (in the [sussol-utilities](https://github.com/sussol/sussol-utilities) npm package) is used to check that the provided credentials authenticate against the provided URL.
* If there is an error (wrong password, server doesn't exist, no internet), the error message is displayed in the connect button
* If the authentication is successful, several details are saved for later use by the app
    * The provided URL is saved to sync against in future, along with the provided credentials to pass in the auth header with every sync request
    * The server should respond to successful authentication with details about the sync site/store to be saved in settings and used by the app, including ServerID, SiteID, StoreID, NameID, SupplyingStoreID, and SupplyingStoreNameID
* If the authentication is successful, the app also begins its initial sync, to get all of the data it needs for the store on that sync site. It will count down the number of records left to sync in the connect button area. For more on this initial sync, see the [initial sync section](#initial-sync).

#### User Authentication
![](images/login.png)

Every time the app is closed and reopened, or the user presses logout, 
A login screen is presented over the top of the app every time
* The app is closed and reopened
* The user presses logout (on the bottom left of the menu/home screen)
* A regular attempt to reauthenticate fails
    * We poll the server every 10 minutes to check that the user's saved credentials are still valid, authenticating in exactly the same way as we do when they press 'Login' (described below)
    * This is to allow a mechanism for locking a user out, as you can change their password on the server and it will essentially end their session (unless they are not connected to the internet)
    * Because the login screen is simply overlayed on top of the app, when they log back in successfully, the app will be open to the same screen as when they were logged out

When the login screen is presented
* If a user has logged in before, the username field will be prefilled with the last successfully logged in user
* The password field will always start blank; there is no 'auto-login' or 'remember me'
* When something has been entered in both the 'username' and 'password' fields, the 'Login' button becomes enabled. Before this, it is disabled.
* When the user taps the 'Login' button, it uses the same authenticateAsync utility as the sync authentication to authenticate against the mSupply server. The mSupply server URL it uses is the one saved in settings from the initial sync.
* If there is an error due to a bad connection to the server (no internet on either end, server down, etc.), we first check to see if we have this user cached
    * If a user with the matching username has logged in successfully before, we will have their last used password stored in the database, so we check the password entered in the password field against the cached value.
        * If the password matches, we allow them to log in, and remove the login window to reveal the app
        * If the password doesn't match, we show an invalid password error in the login button
* If there is any error other than a standard connection failure, or there was a connection failure but we couldn't find their username in the cache
    * The error is displayed in the login button until the user edits either the username or password, at which point it returns to 'Login'. 
    * If the user has not edited either field within 10 seconds, it also returns to 'Login' in case the error is something that could be retried without editing the credentials, e.g. the internet was down temporarily. In these cases it would be confusing if you had to edit your username or password to get the 'Login' button back.
    * We wipe the password in the database entry for that User, if there is one, as an error may mean that the previously cached password is no longer accepted
* If authentication is successful
    * We cache the user's login details, by creating/updating a database entry for that User with their id, username, and password
    * We remove the login page, revealing the app underneath

On the login page, there is also a Language button at the bottom left. 
* Pressing this brings up a language selector modal, allowing the user to choose the current language the app is presented in.

## Database
The app keeps all data in local storage on the device, so that it is accessible offline. We use [realm](http://realm.io/docs/react-native/latest/) as our database, because it
* Is built and optimised specifically for mobile hardware
* Has tight integration with react-native so we don't need to play with native code
* Works on both android and iOS
* Provides a high level interface, taking away coding complexity, e.g. work with data as instances of classes, adding behaviour to the data by adding functions to the class - realm takes care of binding the class each time you retrieve a piece of data of that type
* Gives some of the trickier database behaviour for free, e.g. will automatically lazy-load data in a ListView without us writing special code
* Is being well maintained and regularly updated with new features

We have built an additional layer on top of the realm database, which is kept in a separate repository/npm package, [react-native-database](https://github.com/sussol/react-native-database). Amongst other things, this provides fine-grained change notifications, which at the time we released v1.0 of mobile, weren't available in realm. See the readme of [react-native-database](https://github.com/sussol/react-native-database) for how to subscribe and use these notifications, and the section below on [change notifications](#change-notifications) for specifics on how we use them in mSupply mobile.

Within mobile we have yet another lay on top of that, which provides access to a couple of derived data types. That is, it allows you to query for, e.g., Customer data, which is not actually a data type specified in the schema, but instead a subset of all Name data filtered by isVisible and isCustomer.

#### Data Types
The data types in mSupply mobile's database schema mostly map directly onto a table in mSupply desktop/server. The exceptions are item_line, which is replaced by ItemBatch, transaction_line, which is replaced by TransactionBatch, and the list_master tables, which have the start flipped around to be MasterList. 

The full list of data types:
* Item
* ItemBatch
* ItemStoreJoin
* MasterList
* MasterListItem
* MasterListName
* MasterListNameJoin
* Name
* NameStoreJoin
* NumberSequence
* NumberToReuse
* Requisition
* RequisitionItem
* Stocktake
* StocktakeBatch
* StocktakeItem
* Transaction
* TransactionBatch
* TransactionItem

For the fields in each, see the Schema at the bottom of each file, e.g. ```Item.Schema at the bottom of database/DataTypes/Item.js``` (no point in keeping the details here to go out of date as they are pretty clear in the code)

#### Working with the Database
Realm is a bit different to other databases, but I think it's easier than most once you've learnt it. Below are the functions you'll tend to use, but react-native-database just replicates the API of realm, so see [their documentation](http://realm.io/docs/react-native/latest/) for more details

For querying
* database.objects(dataType) - This is the start of a query, returning all data of that type. Don't worry, it returns a ResultSet rather than the raw data, and the ResultSet loads the data lazily as it is required for display or manipulation, so you won't hog all of the device's memory by running this query.
* results.filtered(filterString, [parameters]) - Once you have a ResultSet out of a database.objects query, you can filter it down to get just the data you want, e.g. ```const searchResults = transactions.filtered('serialNumber BEGINSWITH[c] $0', searchTerm);```
* results.sorted(sortKey, [reverse]) - You can also sort any ResultSet by a certain field name, e.g. ```const sortedResults = searchResults.sorted('serialNumber', true);```
Each call to any of these querying functions returns a new ResultSet, which you can then call either filtered or sorted on again, recursively, forever. Calling filtered on the ResultSet produced by a call to filtered is the same as putting both filter strings together with an 'AND'.

For modifying
* database.write(() => { your code }) - Any code that will modify the database needs to be placed inside a call to database.write. The function takes in a callback function as an argument. All code within this function (we just use an arrow function) will be persisted to the database when the write() returns. In this way it is like starting a transaction, executing the callback function, and then ending the transaction. 
* implicit assignment within a write, i.e. databaseObject.fieldName = 'Hello' - Within a write, any time you assign a value to a field of a database object, it will persist to local storage, so you don't need to do anything more explicit to edit the data. For example, ```database.write(() => {transaction.status = 'finalised';})``` would update the transaction's status to finalised and save that to disk. In contrast, ```transaction.status = 'finalised';``` without a write() wrapping it would only update that transaction's status temporarily in memory, until that variable went out of scope.
* database.save(dataType, object) - This is a Sussol extension that must be called after any series of implicit assignments within a write that updates a database object, to ensure that change listeners are notified of the update
* database.update(dataType, databaseObject) - Use this function to create or modify a whole database object in one swoop. Even to create a new object, we avoid using database.create in places where it is appropriate for that object to already exist. For this reason .update is used heavily in sync so that changes pushed by the server replace the existing data with the same ID. 
* database.create(dataType, object) - Adds a new object of dataType to the database, with the data described in object. As described above .update is preferable when an object with that ID might already exist - .create will throw an error in this case (there are some cases where we are sure an object with that ID shouldn't exist, in which case it is good to have an error if we try to create a duplicate).
* database.delete(dataType, objectOrObjects) - Obviously this one deletes the object (or array of objects) from the database.
Just to reiterate, none of these function calls will successfully persist the data if they are not wrapped by a database.write.

#### Change Notifications
The sussol maintained extension to realm, [react-native-database](https://github.com/sussol/react-native-database) was written to add fine-grained change notifications. 

This allows class instances to be alerted whenever a database object of interest is created, updated, or deleted. We use this in two key places:
* Synchronisation - Any time a database object that syncs is modified, we add it to the sync queue
* Displaying live data - Pages within mSupply Mobile subscribe to be alerted of changes to data types that they display, so that if, e.g., a new customer invoice syncs in, the list of customer invoices updates to display it

To subscribe to notifications of changes:
* database.addListener(callback) - The callback will be called any time a database object is modified. You probably want to put a conditional statement at the top of the callback to check which data type was changed in order to avoid excessive work every time there is a change to the database. The callback will be passed the following parameters:
    * changeType - Whether the change was a create, update, delete, or wipe
    * dataType - The data type of the modified object
    * databaseObject - The database object that was changed in its new form (unless it was deleted)
    * extraParams - Any extra parameters that were passed through to the database.create, .update, .save, .delete, or .deleteAll call. In mSupply mobile we use this to record whether the source of the modification was a sync coming in from the server, in which case we won't respond to the change by adding it to the sync queue (don't need to push anything back that the server has just pushed down!)
* database.removeListener(listenerId) - Be sure to call this when a class instance is destroyed, otherwise the callback will be called but will be unavailable to respond, causing a big old error. The listener id is returned by addListener.

Realm now support fine-grained notifications internally, so at some point we should swap over to using their notification system (see [the docs](https://realm.io/docs/react-native/latest/#notifications)). The main flaw with our home-baked solution is that any changes that are made using the implicit 'assignment within a write' do not call the change listeners. Instead we rely on programmers to call database.save as described above. There is an issue for changing to use realm's solution [here](https://github.com/sussol/mobile/issues/47).

## Synchronisation
![](images/sync-enabled.png)![](images/sync-error.png)


## Pages
Other than the root menu, each page in the app extends the generic page in the react-native-generic-table-page npm package (which is [maintained by Sussol](https://github.com/sussol/react-native-generic-table-page)). Each page defines 
* Its columns 
* A function to return the data, given filtering and sorting details
* The data types that it should respond to changes for (e.g. if displaying a list of customer invoices and a new CI syncs in, the page should refresh to reflect the change and so respond to data of type 'Transaction')
* Optional functions to render particular components
    * Modals, which open in response to certain buttons being pressed (e.g. edit comment)
    * Page Info, which will be displayed at the top left of the page, above the data table
    * The cells, if some cells need to render anything other than just the value as static text, extracted from the row's data using that column's key (e.g. are editable, checkable, etc.)
* Optionally, the render function for the page as a whole, if the layout diverges from the generic layout (e.g. has modals)

#### Menu
![](images/menu.png)

#### Customer Invoices
![](images/customer-invoices.png)

#### Customer Invoice
![](images/customer-invoice.png)

#### Customers
![](images/customers.png)

#### Customer
![](images/customer.png)

#### Supplier Invoices
![](images/supplier-invoices.png)

#### Supplier Invoice
![](images/supplier-invoice.png)

#### Requisitions
![](images/requisitions.png)

#### Requisition
![](images/requisition.png)

#### Stock
![](images/stock.png)

#### Stocktakes
![](images/stocktakes.png)

#### Stocktake Manager
![](images/new-stocktake.png)

#### Stocktake
![](images/stocktake.png)

#### Finalise
![](images/finalise-stocktake.png)

#### Realm Explorer
![](images/realm-explorer.png)

#### First Use/Initial Sync
![](images/first-sync-progress.png)

* If there is an error (did not authenticate, server stopped responding, bad sync record, etc.), the error message will display in the 'Connect' button, ending with 'Tap to retry.' Tapping this button will resume the sync from the point it got to before the error occurred, so if it had already synced 1500 out of 2000 records, it won't have to sync them all again - just the 500 still to go.

## Settings
Settings are kept in the realm database along with the rest of the data. However, they have a different interface to the database, so that a.) settings are easier to add, retrieve, and edit, and b.) we could swap out where they are kept but keep the interface if we wanted (encapsulation!) The repo (and npm package) that sussol maintains, [react-native-database](https://github.com/sussol/react-native-database), provides this settings interface. 

In the settings module's index.js, we keep all of the settings key constants in a javascript object. This is so you can ```import { SETTINGS_KEYS } from './settings';``` and then access the specific key you need - basically provides a centralised point to maintain a consistent, unique set of settings keys that can be changed in one place and have the changes reflected everywhere. It's good practice to use named constants rather than repeating the string literal version of a key throughout a codebase.

## Localization
We extend the react-native-database Settings class to connect it to our localization module. Whenever an interface consumer (user of the Settings class) sets the CURRENT_LANGUAGE, it will ensure the localization module updates the current language. It also ensures the localization module is informed of the current language when the app first starts.

Localization works by providing the strings that will be rendered throughout the app as they are needed, in the language currently set by the user. Currently the only options are English (default) and Tetum. We use the external npm package [react-native-localization](https://www.npmjs.com/package/react-native-localization) to deal with actually selecting the right strings, given a set to choose from and having set a current language key. 

Adding support for a new language is easy, just add it to languageKeys in the localization index.js, and a matching entry in each of the other files in the module (as well as adding the option to the LanguageModal).

## Widgets
The widgets module is a collection of odds and sods, all of them UI components that are self contained, not specific to a particular page, and can be reused. A few examples: PageButton, SyncState, ToggleBar, and the various Modals (ConfirmModal, FinaliseModal, etc.) 

If any are needed for other projects, they can easily have their last dependencies (usually on globalStyles) broken, and be pulled out into their own repo with an associated npm package.