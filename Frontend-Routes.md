The components will be organized as such: 
 - Root
    - BrowserRouter
       - Provider
          - App 
              - NavBar
              - Main
              - Footer

The following routes will render in our App between NavBar and Footer:
- /
  - Homepage
- /login
  - Login Form
- /signup
  - Signup Form
- /:consoleName
  - List of games by console
- /: userId
  - List of games owned by user
- /:gameName
  - Individual game page with request and review forms