## HTML ##
 * GET `/StaticPagesController#root` 

## API ##

 ### users ###
* GET `/api/users-` Returns all User information.
* GET `/api/users/:id` - Returns one Users information for show page.
* GET `/api/users/:userId/` - Returns information on all checkins made by a User.
* POST /api/users - Creates a new User account.
* DELETE /api/users/:id - Deletes a Users account.

 ### session ###
* POST /api/session - Logs User in.
* DELETE /api/session - Logs User out.