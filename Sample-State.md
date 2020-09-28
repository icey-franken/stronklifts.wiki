* example proposal checklist has "entities", "session", "errors", and "ui" - not sure what to do with that. 

* do not need to store all users in redux store state - only current user
```
user: {
  1: {
    id: 1,
    username: 'Demo User'
    currentWorkoutId: 4, //I can store this here, or I can have a separate slice of state called currentWorkout - not sure which is better, OR I can include this in usersWorkoutIds - I'll figure it out the hard way
    workoutIds: [1, 2, 3, 4],
  },
},
```

* current workout (current if started, next if not started - means the same thing - both will be in currentWorkout slice)
```
currentWorkout: {
  4: {
    id: 4,
    workoutDate: 20200831,//null if not started
    exercises: [10, 11, 12], //these are exercise ids used to link
    workoutNotesId: null,
  },
},
```

* past workouts
```
pastWorkouts: {
  1: {
    id: 1,
    workoutDate: 20200825,
    exerciseIds: [1, 2, 3],
    workoutNotesId: 1,
  },
  2: {
    id: 2,
    workoutDate: 20200827,
    exerciseIds: [4, 5, 6],
    workoutNotesId: null,
  },
  3: {
    id: 3,
    workoutDate: 20200829,
    exerciseIds: [7, 8, 9],
    workoutNotesId: null,
  },
}
```

* workout notes - update store so that notes are contained on a workout - no need to have them separate in redux store
```
workoutNotes: {
  1: {
    id: 1,
    description: "Pain in right elbow during squats - adjusted bar position higher on traps and felt better.",
}
```

* exercises, containing those for current workout and past workouts
```
exercises: {
  1: {
    id: 1,
    exerciseName: 'Squat',
    exerciseOrder: 1,
    numSets: 5,
    numRepsGoal: 5,
    workingWeight: 135,
    setIds: [1, 2, 3, 4, 5],
  },
  2: {
    id: 2,
    exerciseName: 'Overhead Press',
    exerciseOrder: 2,
    numSets: 5,
    numRepsGoal: 5,
    workingWeight: 95,
    setIds: [6, 7, 8, 9, 10],
  },
  3: {
    id: 3,
    exerciseName: 'Deadlift',
    exerciseOrder: 3,
    numSets: 1,
    numRepsGoal: 5,
    workingWeight: 225,
    setIds: [11],
  },

...

  10: {
    id: 10,
    exerciseName: 'Squat',
    exerciseOrder: 1,
    numSets: 5,
    numRepsGoal: 5,
    workingWeight: 150,
    setIds: [38, 39, 40, 41, 42],
  },
  11: {
    id: 11,
    exerciseName: 'Bench Press',
    exerciseOrder: 2,
    numSets: 5,
    numRepsGoal: 5,
    workingWeight: 140,
    setIds: [43, 44, 45, 46, 47],
  },
  3: {
    id: 3,
    exerciseName: 'Pendlay Row',
    exerciseOrder: 3,
    numSets: 5,
    numRepsGoal: 5,
    workingWeight: 155,
    setIds: [48, 49, 50, 51, 52],
  },
}
```

* sets
```
sets: {
  1: {
    id: 1,
    setOrder: 1,
    numRepsActual: 5,
  }, 
  2: {
    id: 2,
    setOrder: 2,
    numRepsActual: 5,
  }, 
  3: {
    id: 3,
    setOrder: 3,
    numRepsActual: 5,
  }, 
  4: {
    id: 4,
    setOrder: 4,
    numRepsActual: 5,
  }, 
  5: {
    id: 5,
    setOrder: 5,
    numRepsActual: 3,
  }, 

...

  52: {
    id: 52,
    setOrder: 5,
    numRepsActual: null,
  },
}
```