# Backend Routes

## **HTML**
* `GET` / StaticPagesController#root 

## **API Endpoints**


### `users`
* `GET` /api/users - returns the user information, recent activities, followers, and search featire
* `POST` /api/users - sign up


### `session`
* `POST` /api/session - log in
* `DELETE` /api/session - log out


### `activites`
* `GET` /api/activities/:id - returns route and activity stats (Title, Description, HR, Pace, Elevation Gain for previously seeded data)
* `PATCH` /api/activities/:id - edits activites
* `POST` /api/activities - add activity manually (this feature wont have option to add gps coordinates*
* `DELETE` /api/activies/:id - delete activity


### `likes`
* `POST` /api/activities/:activity_id/likes - like an activity
* `DELETE` /api/activities/:activity_id/likes - unlike an activity


### `comments`
* `POST` /api/activities/:activity_id/comments - comment on an activity
* `DELETE` /api/activities/:activity_id/comments - delete comment an activity



