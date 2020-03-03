## HTML ##
 * GET `/StaticPagesController#root` 

## API ##

 ### users ###

* GET `/api/users` -- Returns all User information.
* GET `/api/users/:id` -- Returns one Users information for show page.
* GET `/api/users/:userId/` -- Returns information on all checkins made by a User.
* POST `/api/users` -- Creates a new User account.
* DELETE `/api/users/:id` -- Deletes a Users account.

 ### session ###

* POST `/api/session` -- Logs User in.
* DELETE `/api/session` -- Logs User out.

 ### events ###

* GET `/events` -- Returns all events list.
* GET	`/events/:id` -- Returns one event question list and participant mode.
* POST `/events` -- Creates new event.
* DELETE `/events/:id` -- Deletes event.


 ### questions ###

* POST `/questions` -- Creates new question.
* PUT/PATCH `/questions/:id` -- Updates existing question..
* DELETE `/questions/:id` -- Deletes question.

 ### vote ###

* POST `/vote` -- Creates new vote for one question.