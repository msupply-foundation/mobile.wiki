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


#### Change Notifications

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

#### Customer Invoices
![](images/customer-invoices.png)

#### Customer Invoice
![](images/customer-invoice.png)

#### Customers
![](images/customers.png)

#### Customer
![](images/customer.png)

#### Requisitions
![](images/requisitions.png)

#### Requisition
![](images/requisition.png)

#### Stock
![](images/stock.png)

#### Stocktakes
![](images/stocktakes.png)

#### Stocktake
![](images/stocktake.png)

#### Stocktake Manager
![](images/new-stocktake.png)

#### Supplier Invoices
![](images/supplier-invoices.png)

#### Supplier Invoice
![](images/supplier-invoice.png)

#### Finalise
![](images/finalise-stocktake.png)

#### Realm Explorer
![](images/realm-explorer.png)

#### First Use/Initial Sync
![](images/first-sync-progress.png)

* If there is an error (did not authenticate, server stopped responding, bad sync record, etc.), the error message will display in the 'Connect' button, ending with 'Tap to retry.' Tapping this button will resume the sync from the point it got to before the error occurred, so if it had already synced 1500 out of 2000 records, it won't have to sync them all again - just the 500 still to go.

#### Menu
![](images/menu.png)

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