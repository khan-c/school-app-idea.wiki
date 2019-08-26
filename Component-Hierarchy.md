## General
* `App`
  * `NavBar` - contains links to pages (user profile, login, logout, register)
  * `Notifications` - recent notifications/action items (new review of student/child, new comment)
  * `Dashboard` - dashboard (table of students/children with recent ratings)

***
## Register / Login Form
* `Register` - account registration form
* `Login` - user login form

***
## User Profile
* `UserProfile` - shows details of user profile (name, email, etc.)

***
## Search
* `Search` - contains a form that sets input to component state, uses state to query database
  * `SearchResults` - queried database results

***
## New Student/Child Form
* `NewStudent/ChildForm` - form for creating new student/child in db

***
## Student/Child Page
* `StudentPage` - page that shows a student's details
  * `StudentInfo` - basic student info (name, age, class)
  * `StudentReviews` - table of reviews and scores

***
## Review Page
* `ReviewPage` - page that shows specific details of the review
  * `ReviewComments` - table/list of comments for that review