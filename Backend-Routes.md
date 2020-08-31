# Backend Routes

## HTML

* GET /
  * add stuff here

## API Endpoints

### session
* GET api/session
  * checks for valid token in cookies
  * if successful, returns currently signed in user (username, email, createdAt, updatedAt)
  * logs user in
* PUT api/session
  * checks for existing username/email and password in database
  * if successful, sets token in cookies and returns newly signed in user (username, email, createdAt, updatedAt)
  * logs user in
* TO ADD: DELETE api/session
  * removes token from cookies
  * logs user out

### users
* GET /api/users
  * returns all users
* TO ADD: GET /api/users/:id
  * returns a single user based on id
* POST /api/users
  * validates user input fields
  * if successful, sets token in cookies and returns newly created user (username, email, createdAt, updatedAt)
  * signs new user up for account and logs user in

### workouts
* GET /api/workouts
  * returns all workouts belonging to a user
* GET /api/workouts/:workoutId
  * returns a single workout belonging to a user
* POST /api/workouts
  * creates a new workout belonging to a user
* PATCH /api/workouts/:workoutId
  * updates an existing workout belonging to a user
* DELETE /api/workouts/:workoutId
  * deletes an existing workout belonging to a user

### add more api endpoints
* exercises - endpoints for creating custom exercises in database
