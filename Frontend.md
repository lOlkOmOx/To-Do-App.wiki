# Component list

![RP913i8W44Ntd8AuxnMCIMFYnfYeSJyfOqCAGmFJXJ7UNQWM58LDUNzc-9zq4nWyJzQ8C6WQmOELdREZ8oG-ySsWzDWnK6zGY16w0NgKguiE4nZPBfLX9Uz2nfLxvSvPhD0HUnqOVOLFoAof3nK-EmMtVsmNXpXVImUZpX26UahhY47JpwMfjWMlwdAFm9Z4IjWgdKp-KU8DL-qji7QqZ_](https://github.com/user-attachments/assets/95df77ee-4b02-4558-b3e0-f430af4dd20e)


# Visual components

* Home
* Register
* Settings
* Today
* TodayHistory
* OldTask
* Container
* TaskCard
* CreateTask
* EditingTask
* ConfirmationModal

## Home

The main parent component for the `/home` route.

* **Child components**: 
  * Settings 
  * Today
  * Container
  * CreateTask
* **Functions**:
  * `getUserData()`: Responsible for fetching user data from the API
  * `handleLogOut()`: Logs the user out and removes their token from localStorage
* **3rd party components**
  * **Bootstrap** - Button, Stack
  * **mdi** - mdiLogout

## Register

Main component for the `/` route. This component is responsible for registering a user or logging them in.

* **Child components**: 
  * none
* **Functions**:
  * `submitForm()`: Called when the user submits the form. This function calls the `authCall` function
  * `authCall()`: Registers the user or logs them in using their email and password. On success, the user receives a token and is redirected to the `/home` route.
* **3rd party components**
  * **Bootstrap** - Card, Button, FloatingLabel, Form

## Settings

In this component, the user can change their name, password, or language.

* **Child components**: 
  * none
* **Functions**:
  * `handleChangeName()`: Changes/Sets the user's name
  * `handleNewPassword()`: Changes the user's password
  * `handleLanguage()`: Changes the user's preferred language
* **3rd party components**
  * **Bootstrap** - Button, Stack, Modal, Form, ButtonGroup
  * **mdi** - mdiContentSaveOutline, mdiCog

## Today

The Today component is responsible for displaying tasks scheduled for today, allowing the user to sort tasks based on their preferences.

* **Child components**: 
  * OldTask
  * TodayHistory
  * TaskCard
* **Functions**:
  * `getTasks()`: Fetches task data from the API.
  * `handleDeleteTask()`: Deletes a task
* **3rd party components**
  * **Bootstrap** - Stack, ProgressBar, Dropdown
  * **mdi** - mdiSort, mdiInformationOutline, mdiCheckCircleOutline

## TodayHistory

This component shows tasks completed today. The user can mark a completed task as unresolved (e.g., in case of a miss-click).

* **Child components**: 
  * none
* **Functions**:
  * `unsolveTask()`: Changes the task state from `solved` to `unsolved`
* **3rd party components**
  * **Bootstrap** - Button, Modal, Table, OverlayTrigger, Tooltip
  * **mdi** - mdiArchiveCheckOutline, mdiInformationOutline, mdiRestart

## OldTasks

If there are any old, incomplete tasks, this component will appear within the Today component. It allows the user to delete, mark as completed, or reschedule these tasks for today.

* **Child components**: 
  * none
* **Functions**:
  * `handleRescheduleTask()`: Reschedule the task for today
* **3rd party components**
  * **Bootstrap** - Button, Modal, Card, Table,  OverlayTrigger, Tooltip 
  * **mdi** - mdiExclamationThick, mdiTrashCanOutline, mdiCheckOutline, mdiCalendarToday, mdiInformationOutline

## Container

The Container component is used for "Later" and "This Week" tasks.

* **Child components**: 
  * TaskCard
* **Functions**:
  * `getTasks()`: Retrieves tasks from the API.
* **3rd party components**
  * **Bootstrap** - Stack, Accordion
  * **mdi** - mdiInformationOutline

## TaskCard

The TaskCard component displays a task, including its name, description, time, and complexity.

* **Child components**: 
  * ConfirmationModal
  * EditingTask
* **Functions**:
  * `solveTask()`: Marks a task as completed.
* **3rd party components**
  * **Bootstrap** - Card, Button, Stack
  * **mdi** - mdiCheckOutline, mdiStarOutline, mdiStar

## CreateTask

This component allows the user to create a new task.

* **Child components**: 
  * none
* **Functions**:
  * `createTask()`: Creates a new task
* **3rd party components**
  * **Bootstrap** - Button, Modal, Form, FloatingLabel
  * **mdi** - mdiPlusThick

## EditingTask

This component allows the user to edit an existing task.

* **Child components**: 
  * none
* **Functions**:
  * `editTask()`: Edits the selected task.
* **3rd party components**
  * **Bootstrap** - Button, Modal, Form, FloatingLabel
  * **mdi** - mdiFileEditOutline

## ConfirmationModal

This component is responsible for confirming the deletion of a task. The user must confirm this action in a modal dialog.

* **Child components**: 
  * none
* **Functions**:
  * `handleDeleteTask()`: Deletes the selected task
* **3rd party components**
  * **Bootstrap** - Button, Modal
  * **mdi** - mdiTrashCanOutline



# Non-visual components
* Translation
* Task
* User

## Translation
* This component creates a context for language settings and is imported into all visual components.

## Task & User
* These components help keep the code clean by separating API calls into separate files. They are imported into the components where an API call is needed.