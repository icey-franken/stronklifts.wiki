See data model [here](https://drawsql.app/app-academy-5/diagrams/stronklifts)

**only data models for workouts are included here for now**
# ~~need to add changes - separate tables for exercise names and working weights!~~


# Users

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| username | string | not null, [indexed], unique |
| email | string | not null, [indexed], unique | 
| ~~session_token~~ | string | not null, [indexed], unique |
| hashedPassword | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* additional info about data table
* what does it mean to say a thing is indexed? Justin has email username and session_token as indexed in details column
* Users hasMany Workouts


# Workouts

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| userId | integer | not null, foreign key | 
| workoutDate | date | not null |

* workoutDate will be used for creating the workout history calendar
* Workouts belongsTo Users
* Workouts hasOne WorkoutNotes
* Workouts hasMany Exercises


# WorkoutNotes

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| workoutId | integer | not null, foreign key | 
| description | text | not null |

* each workout can have notes that belong to it
* WorkoutNotes belongsTo Workouts


# Exercises

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| workoutId | integer | not null, foreign key | 
| exerciseNameId | integer | not null |
| exerciseOrder | int | not null |
| numSets | int | not null |
| numRepsGoal | int | not null |
| workingWeightId| int | not null |

* exercise order is used to decide the order in which each exercise should be rendered for a particular workout
* numSets is the number of set objects to render
* numRepsGoal is used to determine the max value of reps for each set. A user will be able to input a value between 0 and numRepsGoal
* Exercises belongsTo Workouts
* Exercises belongsTo ExerciseNames
* Exercises belongsTo WorkingWeights
* Exercises hasMany Sets


# WorkingWeights

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| workingWeight | integer | not null |

* workingWeight will have units of pounds and is the same for every set of an exercise
* WorkingWeights hasMany Exercises


# ExerciseNames

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| exerciseName | string | not null |

* ExerciseNames hasMany Exercises


# Sets

| Column name | Data Type | Details |
|-|-|-|
| id | integer | not null, primary key |
| exerciseId | integer | not null, foreign key |
| setOrder | integer | not null |
| numRepsActual | integer | allow null |

* setOrder is used to render reps of each set in correct order for a particular exercise
* numRepsActual is a number between 0 and numRepsGoal (on Exercises table). Can be null (i.e. did not attempt set)
* Sets belongsTo Exercises