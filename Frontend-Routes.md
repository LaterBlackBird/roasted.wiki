# User-facing routes

## `/`
This page displays the features of the Roasted app, as well as a navigation bar with login/signup or logout buttons.
* `GET /`

## `/signup`
This page displays a signup form.
* `GET /signup`
* `POST /signup`

## `/coffees`
This page displays all created coffee drinks.  Coffees created by the current user will display options for editing those coffees. 
* `GET /coffees`

## `/coffees/new`
This page displays a form to create a new coffee.
* `GET /coffees/new`
* `POST /coffees/new`

## `/coffees/:id`
This page displays an individual coffee and it's corresponding details.  If the current user created this coffee, they will have the option of updating or deleting this coffee.
* `GET /coffees/:id`
* `PUT /coffees/:id`
* `DELETE /coffees/:id`

##  `/checkins`
This page displays check-ins from all users.  If the current user created the check-in, they will have the option of updating this check-in.
* `GET /checkins`

## `/checkins/new`
This page displays a form to create a new check-in
* `GET /checkin/new`
* `POST /checkin/new`

