# API Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A user that is not logged in may log in, or sign up.  A logged in user may log out.
    * `POST /api/sesssion`
    * `POST /api/users`
    * `DELETE /api/session`

## Coffees
* A logged in user may create a new coffee, and update, or delete those coffees created by that user.  A logged in user can review all created coffees.
    * `POST /api/coffees/:id`
    * `PUT /api/coffees/:id`
    * `DELETE /api/coffees/:id`
    * `GET /api/coffees`

## Check-ins
* A logged in user may create a check-in.  Logged in users can review all check-ins.
    * `POST /api/checkins/:id`
    * `GET /api/checkins/:id`

