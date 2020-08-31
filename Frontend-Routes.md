# Frontend Routes

# ??? confused about this page's organization

Component tree organization:
* Root 
  * Provider 
    * App 
      * NavBar
      * Pages (see below)
      * Footer 

Routes rendered in Pages component:
* / - Homepage
* /login - Log in page
* /signup - Sign up page
* /workouts/:id - Live workout page
  * consider aliasing workout id to a date - more meaningful to user
* /calendar - History
  * maybe /calendar/:monthName-year? E.g. /calendar/aug-2020