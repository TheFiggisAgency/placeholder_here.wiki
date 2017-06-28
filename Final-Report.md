  ______ _             _   _____                       _   
 |  ____(_)           | | |  __ \                     | |  
 | |__   _ _ __   __ _| | | |__) |___ _ __   ___  _ __| |_ 
 |  __| | | '_ \ / _` | | |  _  // _ \ '_ \ / _ \| '__| __|
 | |    | | | | | (_| | | | | \ \  __/ |_) | (_) | |  | |_ 
 |_|    |_|_| |_|\__,_|_| |_|  \_\___| .__/ \___/|_|   \__|
                                     | |                   
                                     |_|                   
_by The Figgis Agency_

## System Testing

The bulk of our system testing was done manually, but some of our programmatic tests breach into the definition of system tests due to the fact that most were not pure unit tests (in that we relied on state from earlier in the test; e.g. We call `course.add_student(student)` and then assert that `course.has_student(student)` is true rather than just checking to see if the database was updated correctly).

Our manual system tests largely revolved around testing each of the routes individually, taking care to make sure application state is updated accordingly. Some routes' success is predicated on other routes' success, so it is possible for one of these checks to fail even if the route explicitly being tested itself has not failed, but if there is any failure of any of these checks, that is a bug somewhere in the app.

#### Glossary

The phrase "you should get an error/warning that says _____" or similar means the page should refresh and show yellow/red boxes with messages stacking from the top right.

The phrase "the _____ page should reflect that" implies that the proper behavior of the page in response to the application state has been described under that page's route. If the proper behavior is not exhibited, the problem could lie either with the page not properly reflecting the application state or with the current test not properly affecting the application state.

### Pages

#### / (Home Page)

- The home route should load the "log in" screen when not logged in.
- The home route should load the course list when logged in (generally).
- The home route should show "You are not a Teacher" if you have yet to register as a Teacher and show you a button to register as a teacher
- The home route should show "You are not a Student" if you have yet to register as a Student and show you a form to register as a student with UNI
- The home route should not show any section for TAing if you have not been assigned as a TA for a course
- The home route should show a log out button on the top left
- If you are registered as a teacher:
  - The home route should show a form to add a class with a name
  - The home route should say "You don't teach any classes yet" if you have not added any courses yet or if you have deleted all of the courses you've ever made
  - The home route should show all courses you do teach if you have added courses, with a button to open or close the attendance window, depending on its current state, the secret code if the attendance window is already open, a button to view the course, and a button to delete the course for each course.

- If you are registered as a student:
  - The home route should show "You don't take any courses yet." if you have not been enrolled in any courses
  - The home route should show a table of all courses you are enrolled in as a student with a "sign in" form asking for a secret code if the attendance window is open and you have not signed in. If it's closed, there should be no information, and if you've already signed into the open attendance window it should tell you that.

- If you are a TA
  - The home route should show you a list of courses you TA, with a button to open or close the attendance window, depending on its current state, the secret code if the attendance window is already open, and a view button for each course. If the attendance window is open, there should also be a button allowing you to sign in. If it's closed, there should be no information, and if you've already signed into the open attendance window it should tell you that.

#### /courses/<int:course_id> (Course Page)

- An error page should show if the course does not exist or if the user is neither the teacher nor a TA of the course
- There should be links to log out and to the home page
- There should be a status report of the attendance window (stating whether it's open or closed, and the secret if the attendance window is open)
- There should be a button to open or close the attendance window
  - If the user is a TA and not signed in, there should be a button to sign into the attendance window
- There should be a list of students (or not if there are no students)
  - Each student should have a name, email, and accurate attendance record.
  - Teachers should also be able to remove the student from the course or view individual attendance records
- If you're a teacher, there should be a form for adding one student, or for bulk adding a student
  - Try the import file button. You should be prompted to select a file. Once you select, the contents of that file should be appended to the contents of the text field
  - Any file should be accepted by the import file button
- TAs should be displayed functionally identically to students in every way here, so check the two previous points for TAs, including bulk add.

#### /courses/<int:course_id>/students/<int:student_id>/records

#### /courses/<int:course_id>/tas/<int:ta_id>/records

(Records page)

- The page should serve an error if the course does not exist, the student does not exist, the student is not a student of the course, the TA does not exist, the TA is not a TA of the course, or the logged in user does not teach the course
- There should be a list of attendance windows with their open and close times and a button that says whether the student or TA signed into that attendance window. Clicking that button should attempt to toggle the individual attendance record.

### Interaction

#### POST /login

- Starting from the home route logged out, pressing the log in button should redirect you to Google's OAuth screen

#### POST /courses/<int:course_id>/sessions

- On the home page
  - As a Teacher looking at the "You teach" course list, click the button to open the attendance window. The window should open and the home page should reflect that.
  - As a TA looking at the "You TA" course list, click the button to open the attendance window. The window should open and the home page should reflect that.
  - Try both of the above as a user who is both a teacher and a TA
  - Try both of the above as a user who is also a student of the course
- On the course page
  - As a Teacher, click the button to open the attendance window. The window should open and the course page should reflect that.
  - As a TA, click the button to open the attendance window. The window should open and the course page should reflect that.
- Repeat both of the above with "closing" the attendance window rather than opening.
- Make sure a TA can close a window opened by a teacher and a teacher can close a window opened by a TA.

#### 