## HTML
* `GET / StaticPagesController#root`
## API Endpoints
###  users
* `GET /api/users` - returns the organizer information of displayed events and for the User Search feature

* `POST /api/users` - sign up
###  session
* `POST /api/session` - log in

* `DELETE /api/session` - log out
### events
* `GET /api/events` - returns relevant events (filtered by data/params)

* `GET /api/events/:id` - returns event

* `POST /api/events` - creates an event

* `PATCH /api/events/:id` - edit an event

* `DELETE /api/events/:id` - remove an event
### tickets
* `GET /api/events/:event_id/tickets` -return ticket information

* `POST /api/events/:event_id/tickets` - creates tickets

### purchasedTickets

* `Post /api/users/:user_id/puchased_tickets`  --return all tickets under current user 
### collections 
* `GET /api/users/:user_id/colletions` - returns current user collections (filtered by data/params)

* `GET /api/users/:user_id/colletions/:collection_id` - returns a collection

* `POST /api/users/:user_id/colletions` - creates a collection

* `PATCH /api/users/:user_id/colletions` - edit a collection

* `DELETE /api/users/:user_id/colletions/:collection_id` - remove a collection