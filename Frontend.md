# Component list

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

Main parent component for `/home` route.

* **Child components**: 
  * Settings 
  * Today
  * Container
  * CreateTask
* **Functions**:
  * `getUserData()`: This function is responsible for fetching user data from api
  * `handleLogOut()`: Responsible for log user out and remove his token from localStorage
* **3rd party components**
  * **Bootstrap** - Button, Stack
  * **mdi** - mdiLogout

## Register

Main component for `/` route. This component is responsible for registering user or logging in.

* **Child components**: 
  * none
* **Functions**:
  * `submitForm()`: Called if user try to submit his form. This function calls a authCall function
  * `authCall()`: Register user or logged him in by using his password and email. As response user get generated token and will be redirected to `/home` route.
* **3rd party components**
  * **Bootstrap** - Card, Button, FloatingLabel, Form

## Settings

In this component can user change his name, password or language.

* **Child components**: 
  * none
* **Functions**:
  * `handleChangeName()`: Changing/Setting user's name
  * `handleNewPassword()`: Changing user's password
  * `handleLanguage()`: Changing user's prefered language
* **3rd party components**
  * **Bootstrap** - Button, Stack, Modal, Form, ButtonGroup
  * **mdi** - mdiContentSaveOutline, mdiCog

## Today

Today component is responsible for showing user tasks scheduled for today, allowing user to sort tasks depending on his preferences.

* **Child components**: 
  * OldTask
  * TodayHistory
  * TaskCard
* **Functions**:
  * `getTasks()`: This function is responsible for fetching task data from api.
  * `handleDeleteTask()`: Deleting task
* **3rd party components**
  * **Bootstrap** - Stack, ProgressBar, Dropdown
  * **mdi** - mdiSort, mdiInformationOutline, mdiCheckCircleOutline

## TodayHistory

This component shows user what tasks has been done today. User can set done task as unsolved (ex. in case of miss-click)

* **Child components**: 
  * none
* **Functions**:
  * `unsolveTask()`: Sets a task state from `solved` to `unsolved`
* **3rd party components**
  * **Bootstrap** - Button, Modal, Table, OverlayTrigger, Tooltip
  * **mdi** - mdiArchiveCheckOutline, mdiInformationOutline, mdiRestart

## OldTasks

If there are any old uncomplete task found, this component will appear inside a today component. This component shows old tasks and user can delete them, set as solved or reschedule for today.

* **Child components**: 
  * none
* **Functions**:
  * `handleRescheduleTask()`: Set task date to today's date
* **3rd party components**
  * **Bootstrap** - Button, Modal, Card, Table,  OverlayTrigger, Tooltip 
  * **mdi** - mdiExclamationThick, mdiTrashCanOutline, mdiCheckOutline, mdiCalendarToday, mdiInformationOutline

## Container

Container is a component used for Later tasks and This week tasks.

* **Child components**: 
  * TaskCard
* **Functions**:
  * `getTasks()`: Getting tasks from api
* **3rd party components**
  * **Bootstrap** - Stack, Accordion
  * **mdi** - mdiInformationOutline

## TaskCard

TaskCard is responsible for showing a task - name, desctiption, time and complexity.

* **Child components**: 
  * ConfirmationModal
  * EditingTask
* **Functions**:
  * `solveTask()`: Setting task as solved
* **3rd party components**
  * **Bootstrap** - Card, Button, Stack
  * **mdi** - mdiCheckOutline, mdiStarOutline, mdiStar

## CreateTask

With this component can user create a new task.

* **Child components**: 
  * none
* **Functions**:
  * `createTask()`: Creating a new task
* **3rd party components**
  * **Bootstrap** - Button, Modal, Form, FloatingLabel
  * **mdi** - mdiPlusThick

## EditingTask

With this component can user create a new task.

* **Child components**: 
  * none
* **Functions**:
  * `editTask()`: Editing the selected task
* **3rd party components**
  * **Bootstrap** - Button, Modal, Form, FloatingLabel
  * **mdi** - mdiFileEditOutline

## ConfirmationModal

This component is responsible for deleting a task. User have to confirm this action in modal dialog.

* **Child components**: 
  * none
* **Functions**:
  * `handleDeleteTask()`: Deleting the selected task
* **3rd party components**
  * **Bootstrap** - Button, Modal
  * **mdi** - mdiTrashCanOutline



# Non-visual components
* Translation
* Task
* User

## Translation
* This component creates Context for Language settings and is imported into all visual components.

## Task & User
* This components helps to make code clean and separates api calls into separated file. They are imported into components, where an api call is used.