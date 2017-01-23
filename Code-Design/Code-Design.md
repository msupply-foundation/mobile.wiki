## Global Code Design Choices

### Coding Conventions
We follow the airbnb javascript and react style guides: https://github.com/airbnb/javascript

## Authentication

## Database

#### Change Notifications

## Synchronisation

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


#### Customer Invoice

#### Customers

#### Customer

#### Requisitions

#### Requisition

#### Stock

#### Stocktakes

#### Stocktake

#### Stocktake Manager

#### Supplier Invoices

#### Supplier Invoice

#### Realm Explorer

#### First Use/Initial Sync

#### Menu

## Styling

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