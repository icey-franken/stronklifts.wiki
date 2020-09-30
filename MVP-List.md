# MVP List

Stronklifts description

## 1. [DONE] Hosting on Heroku (start/end 8/30/2020 - ~1 h)

## 2. [DONE] User Auth (start 8/31/2020 - ~10 h)
### login (est. 5 h)
* ~2 h for basic setup
* ~3 h for styling
### sign up (est. 3 h)
### logout (est. 2 h)
### demo user (done)

## 3. Production README

## 4. Workout page

### [DONE] Start a new workout (create)
* should be accessible from a link on homepage
* should load current workout view based on one of two default days (A/B)
  * A/B workout displayed based on previous workout
* should load working weights based on if last exercise successful or not
  * if successful attribute on most recent exercise is true, increment working weight by 5 lbs
  * if successful is false on exercise entry and number of fails < 3, keep same working weight
  * if successful is false on exercise entry and number of fails >= 3, working weight should automatically be decremented by 20%

### View current workout (read)
* display exercises for the workout (default program is 3)
* display empty clickable circles on load representing each set (default is 5)
* display working weight for each exercise
* [TODO] display note field and allow user input
* [TODO] display workout date with a clickable dropdown that brings up a calendar

### Update current workout (update)
* update each set circle on a click to change number of reps completed (default goal reps is 5)
* [TODO] update working weight by clicking on current working weight
* save updated workout by clicking workout complete button

### [DONE] Delete current workout (delete) 

## 5. History page

### View workout history - basic functionality complete - add styling
* simple display with each workout summarized on ~1 line
* each workout line has buttons to edit or delete
* clicking edit button should bring up the workout page view for the selected workout

## 6. Calendar page

### View by month
* highlight workout days with red circles
* link each workout day (red circle) to a workout view
  * clicking on a workout day should bring user to the edit page for that workout
  * clicking on a non-workout day should do nothing
* arrow buttons to change month

## 7. Graph page

* base design on robinhood.com plots
* show a plot of working weight vs time for each lift
* allow user to select individual exercises or all
  * could also display a graph for each exercise on one page view
  * better yet - have sticky buttons for each exercise (and all) that user can click to choose to view whatever comparison they would like.
* allow user to select different time periods (1 month, 3 month, 1 year, all time) 
* consider implementing a bodyweight tracker as well - would need to add a bodyweight field on the workout page as well

## 8. Demos page

* links to reputable form demo videos and text descriptions of exercises
* could also include a list of cues for each exercise along with explanations

## 9. Custom exercises/workouts

### Allow user to customize set/rep ranges of an existing exercise

### Allow user to create a custom exercise and add set/rep ranges

### Allow user to add a custom exercise to an existing program

### Allow user to add default/custom exercises to a new program