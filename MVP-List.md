# MVP List

Stronklifts description

## Hosting on Heroku (start/end 8/30/2020 - ~1 h)

## User Auth (start 8/31/2020 - ~10 h)
### login (est. 5 h)
* ~2 h for basic setup
* ~3 h for styling
### sign up (est. 3 h)
### logout (est. 2 h)
### demo user (done)

## Workout page

### Start a new workout (create)
* should be accessible from a link on homepage
* should load current workout view based on one of two default days (A/B)
  * A/B workout displayed based on previous workout
* should load working weights based on if last exercise successful or not
  * if successful is false and number of fails is 3, working weight should automatically be decremented

### View current workout (read)
* display exercises for the workout (default program is 3)
* display clickable circles representing each set (default is 5)
* display working weight for each exercise

### Update current workout (update)
* update each set circle on a click to change number of reps completed (default goal reps is 5)
* update working weight by clicking on current working weight

### Delete current workout (delete) 

## Calendar page

### View by month
* highlight workout days with red circles
* link each workout day (red circle) to a workout view

## Custom exercises/workouts

### Allow user to customize set/rep ranges of a program

### Allow user to create a custom exercise and add set/rep ranges

### Allow user to add a custom exercise to an existing program