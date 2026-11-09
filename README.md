# CSC402

# Semester App — Part 1



## StudyPlanner



This project is the first part of the CSC402 Semester App.

##### &#x20;Features

* Displays a greeting
* Shows total study tasks
* Shows completed tasks
* Displays progress such as 3 of 7 done
* Allows the user to mark one task as done
* Uses a stateless PlannerHomeScreen
* State is owned by PlannerHomeRoute
* Includes two different Compose previews

## 

## Submission Evidence

The required screenshots are available in:

docs/Screenshots

* P1\_1\_Sketch.png
* P1\_5\_Preview\_NothingDone.png
* P1\_5\_Preview\_AllDone.png
* P1\_6\_RunningApp\_AfterTap.png

## 

## Technologies

* Kotlin
* Jetpack Compose
* Material 3
* Android Studio



## Semester App — Part 2



##### &#x20;Features Added

\- Added a Task Detail screen

\- Added Navigation Compose between Planner Home and Task Detail

\- Added typed routes using @Serializable

\- Passed the selected task title to the detail screen

\- Added Share functionality using ACTION\_SEND

\- Added Back navigation using popBackStack()

\- Added two Task Detail previews



#### Part 2 Submission Evidence

The screenshots are available in:



docs/Screenshots



\- P2\_1\_SketchAndMap.png

\- P2\_HomeScreen.png

\- P2\_TaskDetailScreen.png

\- P2\_ShareSheet.png

\- P2\_DetailPreview1.png

\- P2\_DetailPreview2.png



## Semester App Part 4



Features Added



\* Added a StudyTask data class with task ID, title, course, and completion state

\* Updated PlannerUiState to use a list of StudyTask

\* Computed task progress directly from the task list

\* Added a reusable and stateless TaskItem composable

\* Added a Checkbox to mark tasks as done

\* Displayed tasks using LazyColumn

\* Added stable item keys using task IDs

\* Updated completion state using map and copy

\* Added navigation from a task row to the Task Detail screen

\* Preserved task completion state while navigating back

\* Added three Compose previews



#### Part 4 Submission Evidence



The required screenshots are available in:



docs/Screenshots



\* P4\_1\_TaskRowSketch.png

\* P4\_TaskItem\_NotDone\_Preview.png

\* P4\_TaskItem\_Done\_Preview.png

\* P4\_HomeScreen\_Preview.png

\* P4\_RunningList\_2Done.png

\* P4\_TaskDetailScreen.png



##### Lab 7 — Semester App Part 4



Features Added

\- Added a `StudyTask` data class with task ID, title, course, and completion state

\- Updated `PlannerUiState` to use a list of `StudyTask`

\- Computed task progress directly from the task list

\- Added a reusable and stateless `TaskItem` composable

\- Added a `Checkbox` to mark tasks as done

\- Displayed tasks using `LazyColumn`

\- Added stable item keys using task IDs

\- Updated task completion using `map` and `copy`

\- Added navigation from a task row to the Task Detail screen

\- Preserved task completion state while navigating back

\- Added three Compose previews



##### Lab 7 Submission Evidence

The required screenshots are available in:



`docs/Screenshots`



\- `P4\\\_1\\\_TaskRowSketch.png`

\- `P4\\\_TaskItem\\\_NotDone\\\_Preview.png`

\- `P4\\\_TaskItem\\\_Done\\\_Preview.png`

\- `P4\\\_HomeScreen\\\_Preview.png`

\- `P4\\\_RunningList\\\_2Done.png`

\- `P4\\\_TaskDetailScreen.png`





###### AI Use \& Disclosure Log



##### Lab 4 — Semester App Part 1



Date: 12/10/2026

AI Tool: ChatGPT



###### How AI was used:

I used ChatGPT to help me understand the Lab 4 requirements and guide me step by step while building Semester App Part 1. It helped me create the PlannerUiState, organize the stateless PlannerHomeScreen, create the Route that owns the state, prepare two different previews, and understand how the state and events should flow between the Route and the Screen.



###### Changes and work completed by me:

I created and edited the project files in Android Studio, tested the application on the emulator, tested the button that marks a task as done, created the hand-drawn screen sketch and state notes, captured the required screenshots, created the README documentation, and uploaded the project and evidence to GitHub.





##### Lab 5 — Semester App Part 2



Date: 19/10/2026

AI Tool: ChatGPT



###### How AI was used:

I used ChatGPT to help me understand the Lab 5 requirements and guide me step by step while implementing Semester App Part 2. It helped me add Navigation Compose and Kotlin serialization, create typed routes using @Serializable, update PlannerHomeScreen to send task click events, create the TaskDetailScreen, implement navigation between Planner Home and Task Detail, and add the Share intent.



###### Changes and work completed by me:

I created and edited the files in Android Studio, added the task list and navigation, tested the Home and Task Detail screens on the emulator, tested the Back button and Share sheet, created and adjusted the Task Detail sketch and navigation map, captured the required screenshots and previews, updated the README, and pushed the completed Part 2 project to GitHub.







##### Lab 6 — Study Planner Route, Screen and ViewModel



Date: 26/10/2026

AI Tool: ChatGPT

###### 

###### How AI was used:

I used ChatGPT to help me understand the Lab 6 guide and complete the TODOs step by step. It helped me add the ViewModel Compose dependency, connect the ViewModel to the Route, manage the draft text using rememberSaveable, implement adding new tasks, display the task list, and connect the text field and Add button events.



###### Changes and work completed by me:

I copied the provided starter files into my existing StudyPlanner project, updated the package names, completed the TODOs in Android Studio, connected StudyPlannerRoute to my existing navigation setup, and tested the application. I tested adding tasks, empty input, rotation while typing, rotation after adding tasks, and closing the application from Recents. I confirmed that the draft and task list survive rotation and that the task list resets after the app is fully closed. I then committed and pushed the completed Lab 6 work to GitHub.





###### AI Use \& Disclosure Log

&#x20;Date: 02/11/2026



###### AI Tool: ChatGPT



###### How AI was used:  

AI was used to help understand the Lab 7 Semester App Part 4 requirements, create the `StudyTask` structure, implement the reusable `TaskItem`, use `LazyColumn`, connect task completion events, preserve task state during navigation, and prepare the required previews.



###### Work completed by the student:  

I created and edited the project files in Android Studio, tested task completion and navigation in the emulator, verified that task state remained after returning from the detail screen, created the required sketch, generated the previews, captured the required screenshots, and organized the submission files in GitHub.



#### Lecture 8 \& Lecture 10 — Today Screen and Room Database



##### Lecture 8

\- Added the Today screen

\- Added `TodayUiState`

\- Added `TodayViewModel`

\- Added task loading using StateFlow

\- Added task completion messages using Snackbar

\- Added a Help message

\- Used `collectAsStateWithLifecycle`

\- Used `LaunchedEffect` and `rememberCoroutineScope`



##### Lecture 10

\- Added Room database persistence

\- Converted `StudyTask` into a Room Entity

\- Added `StudyTaskDao`

\- Added `StudyDatabase`

\- Added `TaskRepository`

\- Replaced the fake repository with Room

\- Added the ability to create new tasks

\- Saved task completion state in the database

\- Tasks remain after the app is fully closed and reopened

\- Verified saved data using Database Inspector



##### Testing

\- Added a new task successfully

\- Verified the “Task added” message

\- Marked a task as done

\- Verified the “Marked as done” message

\- Closed and reopened the app and confirmed tasks were still saved

\- Verified rows in the `study\_tasks` table using Database Inspector

