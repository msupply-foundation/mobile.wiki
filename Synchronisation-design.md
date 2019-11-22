## Overview

* In order to maintain up-to-date data, mSupply Mobile regularly syncs with an mSupply server whenever there is internet available.
* Mobile synchronisation uses a similar mechanism to that used by satellite sync sites in a desktop/server  setup. For more information on mSupply synchronisation, see the mSupply user manual.

## Sync protocol

### "Safe" sync

* To ensure records sent by the remote site are received by the central server, all records remain in the sync queue until an acknowledgement response is received from the server.
* To ensure records sent by the central server are received by the remote site, all records remain in the sync queue until a POST request is made to the `acknowledged_records` endpoint. mSupply Mobile will not make this request until all records from the central server have been successfully integrated into local storage. 
* Incoming record integration is performed inside a transaction, such that records can be rolled back in the event of a crash. No acknowledgement will be sent in this event, maintaining consistency between local and remote databases.
* In the rare event that records are integrated before an acknowledgement can be sent, duplicate records will be appropriately handled during the next sync.

### "Push-pull"

* mSupply Mobile synchronises with the server using a "push-pull" protocol, meaning local changes are pushed to the server before remote changes are pulled down. 
* If any local changes have been heard since the last sync, these will be pushed from local storage to the server database.
* If any remote changes have been made since the last sync, these will be pulled down from the server database and into local storage.
* By pushing before pulling, responsibility for handling inconsistencies or conflicts is handed off to the sync server. If a conflict occurs between local and remote data, the server is responsible for detecting this and appropriately reconciling the data sets.

### "Push"

The following describes the algorithm for pushing local records to the central server:

```
Order sync_queue by most recent
While sync_queue is not empty
  For each record in next 20 records in sync_queue
    Generate record JSON, i.e. sync_record_ID, change_type, record_ID, record_state
    Post record JSON to the /sync/v2/queued_records endpoint
    When acknowledgment record received from the server
      Delete record from sync_queue
```

### "Pull"

The following describes the algorithm for pulling local records from the central server:

TODO.

## Initial sync

* Initial sync is performed during initial setup, immediately after the sync site is authenticated. See [authentication](https://github.com/openmsupply/mobile/wiki/Authentication-design) for more details on the authentication process. 
* The initial sync process consists of the following steps:
  * A request is made to the `/sync/v2/initial_dump` endpoint, which triggers the server to generate sync records for all data belonging to the site to be synchronised.
  * A follow up request is made to the server for all generated records.
* If an error occurs, the sync can be manually resumed. The initial dump should not be regenerated.
* After initial sync is successfully completed:
  * The initialisation status is updated in local storage.
  * The sync queue is enabled.
  * The database listener is enabled for changes to local data. 

## Automatic Sync

* mSupply Mobile will automatically attempt to sychronise with the server every 10 minutes.
* If any error occurs during the sync process, the process will terminate and be resumed at the next time interval. 