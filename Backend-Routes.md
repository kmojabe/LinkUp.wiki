## HTML
GET / StaticPagesController#root
## API Endpoints
### users
* GET /api/users
* POST /api/users
### session
* POST /api/session - log in
* DELETE /api/session - log out
### events
* GET /api/events/:id - returns event
* POST /api/events - creates a event
* PATCH /api/events/:id - edit a event
* DELETE /api/events/:id - remove a event
### groups
* GET /api/groups - returns relevant groups (filtered by data/params)
* GET /api/groups/:id - returns group
* POST /api/groups - creates a group
* PATCH /api/groups/:id - edit a group
* DELETE /api/groups/:id - remove a group
### categories