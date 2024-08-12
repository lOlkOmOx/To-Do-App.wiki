# API Endpoints
* **auth**
  * /register
  * /login
  * /changePassword
* **user**
  * /changeName
  * /changeLanguage
  * /get
* **task**
  * /create
  * /delete
  * /edit
  * /changeState
  * /getToday
  * /getThisWeek
  * /getLater

***


## User/changeName
  ```
  const dToIn = {
    "email": "randomEmail@email.com",
    "newName": "Thomas"
  }

  const dToOut = {
    "message": "Name successfully changed"
  }
```
**Endpoint algorithm**
1. Authenticate
2. Check if user exists
   `If no user exists, return 400`
3. If new name is the same as old name
   `Return 400, nothing to change`
4. Set new user's name
5. `Return 200, successfully changed`