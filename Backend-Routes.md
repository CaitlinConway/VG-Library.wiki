# API Endpoints

### Users
- GET api/users
  - returns all users
- Get api/users/:userId
  - returns user based on wildcard ID
- POST api/users
  - Sign-up for an account
- DELETE api/users/logout
  - Logs out
- POST api/users/login
   - Logs in user

### Games
- GET api/games
  - returns all games
- GET api/games/:consoleID
  - returns all games with wildcard consoleID

### Library
- GET api/library/:userID
  - returns a library based on wildcard userId

### Console
- GET api/consoles
  - returns all consoles

### Requests
- GET api/requests
  - returns all trades
- GET api/requests/:requestId
  - returns a request based on wildcard requestId
- POST api/requests
  - creates a game request between user libraries
- DELETE api/requests
  - cancel a game request

### Reviews
- GET api/reviews/:gameId
  - return all reviews for wildcard gameID
- POST api/reviews/:gameID
  - post a review for wildcard gameID
- PUT api/reviews/:gameID
  - Update a review for wildcard gameId
- DELETE api/reviews/:gameID
  - Delete a review for wildcard gameId