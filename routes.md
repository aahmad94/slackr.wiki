## HTML 

* ```GET /``` StaticPagesController#root

## Rails API Endpoints

### users

* ```GET /api/users``` - returns the user information for subscribers belonging to a channel or room and the direct message  user search feature
* ```GET /api/users/:id``` - returns the information for a specified user from json user show page
* ```POST /api/users``` - sign up; on success login 

### session

* ```POST /api/session``` - login user
* ```DELETE /api/session``` - log out user

### channels 

* ```GET /api/channels``` fetch json corresponding to channels index 
* ```GET /api/channels/:id``` fetch json corresponding to channel show page; includes all messages
* ```POST /api/channels``` create a new channel and update json for channels index 
* ```DELETE /api/channels/:id``` delete a channel and update json for channels index

### rooms 

* ```GET /api/rooms``` fetch json corresponding to rooms index 
* ```GET /api/rooms/:id``` fetch json corresponding to room show page; includes all messages
* ```POST /api/rooms``` create a new room and update json for rooms index 
* ```PATCH /api/rooms/:id``` add user to room and update json for rooms index 
* ```DELETE /api/rooms/:id``` delete a room and update json for rooms index

## Front End

* ```/``` - homepage 
* ```/login``` - auth login form
* ```/signup``` - auth sign up form
* ```/feed/channels/:id``` - message feed, will render components for the sidebar, message feed, message form, and navbar
* ```/feed/rooms/:id``` - message feed, will render components for the sidebar, message feed, message form, and navbar