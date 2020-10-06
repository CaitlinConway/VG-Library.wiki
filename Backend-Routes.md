# API Endpoints

### Users
- GET api/users
  - returns all users
- Get api/users/:userId
  - returns user based on wildcard ID
- Post api/users
  - Sign-up for an account

### Games
- GET api/games
  - returns all games
- POST api/games
  - creates a review
- PUT api/stocks/:stockId
  - edits a review based on wildcard stockID
- DELETE api/stocks/:stockId
  - deletes a review based on wildcard stockID

### Watchlist
- GET api/watchlist/:userID
  - returns a watchlist based on wildcard userId

### Trades
- GET api/trades
  - returns all trades
- GET api/trades/:tradeId
  - returns a trade based on wildcard tradeId