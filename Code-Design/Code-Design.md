## Global Code Design Choices

### Coding Conventions
We follow the airbnb javascript and react style guides: https://github.com/airbnb/javascript

### Authentication

### Database

##### Change Notifications

### Synchronisation

### Pages
Other than the root menu, each page in the app extends the generic page in the react-native-generic-table-page npm package (which is [maintained by Sussol](https://github.com/sussol/react-native-generic-table-page)). Each page defines its own columns and 

### Styling

### Settings


### Widgets
The widgets module is a collection of odds and sods, all of them UI components that are self contained, not specific to a particular page, and can be reused. A few examples: PageButton, SyncState, ToggleBar, and the various Modals (ConfirmModal, FinaliseModal, etc.) 

If any are needed for other projects, they can easily have their last dependencies (usually on globalStyles) broken, and be pulled out into their own repo with an associated npm package.