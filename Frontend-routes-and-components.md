Our components are organized as follows:
* `Root`
   *  `App`
      * `NavBar`
      * (main component goes here)
      *  `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
   * `Home`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/events`
    * `eventIndex`
        * `EventIndexItem(tags)`
* `/users/:userId`
    * `ProfileComponent`
    * `EventIndex`
        * `EventIndexItem`
* `/event/new`
   * `EventForm`
* `/events/:eventId`
   * `EventShow`
* `/events/:eventId/edit`
   * `EventForm`
* `/users/:userId/collection/new`
   * `CollectionComponentForm`
* `/users/:userId/collection`
   * `CollectionComponents` 
   * `CollectionCompentsItem`
