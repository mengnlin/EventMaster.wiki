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
    * `EventIndex`
        * `EventIndexItem(tags)`
* `/users/:user_id`
    * `ProfileComponent`
    * `EventIndex`
        * `EventIndexItem`
* `/event/new`
   * `EventForm`
* `/events/:eventId`
   * `EventShow`
* `/events/:eventId/edit`
   * `EventForm`
* `/users/:user_id/components/new`
   * `CollectionComponentForm`
* `/users/:user_id/components`
   * `CollectionComponents` 
   * `CollectionCompentsItem`
