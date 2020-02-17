## Prerequisites

* Before continuing, make sure you have installed all the required [prerequisites](https://github.com/openmsupply/mobile/wiki/Prerequisites).

## Installation

* Clone the repo: `git clone https://github.com/openmsupply/mobile.git`.
* Setup local node environment as specified in `.nvmrc`: `nvm install && nvm use`.
* Setup Java using sdkman: `sdk use java 10.0.2-zulu` 
* Install/update app dependencies: `yarn install`. Note: this process can take some time, be patient!

## Running

* Using Android Studio. Go to Configure > AVD Manager. Run the [Android emulator](https://github.com/openmsupply/mobile/wiki/Android)
* Make sure: 
  1. No mSupply Mobile is installed on the device
  2. Previous Bundler Terminal windows are closed!
  3. Java version and NVM version are correctly set.
* Run the command to start mSupply on the Android emulator: `react-native run-android`