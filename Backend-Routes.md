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

* GET `/api/events` -- Returns all events list.
* GET	`/api/events/:id` -- Returns one event question list and participant mode.
* POST `/api/events` -- Creates new event.
* DELETE `/api/events/:id` -- Deletes event.


 ### questions ###

* POST `/api/event/questions` -- Creates new question.
* PUT/PATCH `/api/event/questions/:id` -- Updates existing question..
* DELETE `/api/event/questions/:id` -- Deletes question.

 ### vote ###

* POST `/vote` -- Creates new vote for one question.