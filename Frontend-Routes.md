Our components are organized as follows:

* Root
  * App
    * NavBar
    * `(main component goes here)`
    * Footer


The following routes, defined in App, will render components between NavBar and Footer.

* `/` : **splash**
* `/login` : **SessionForm**
* `/signup` : **NewUserForm**

`./activity..`
* `/activity/form` : **ActivityForm**
* `/activity/:activity_id` : **ActivityItem**

`./routes..`
* `/route/form` : **RouteForm**
* `/route/:route_id` : **RouteItem**
* `/route` : **Routes**

`./users..`
* `/users/:userId` : **userProfile**


* `/feed` : **ActivitieFeed**

