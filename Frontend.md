# Component list

# Visual components

* Home
* Register
* Settings
* CreateTask
* Container
* Today
* TaskCard
* OldTask
* TodayHistory
* EditingTask
* ConfirmationModal

# Non-visual components
* Task
* User
* Translation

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