# Sample State

{
 - Entities: {
      - users: 
          ```
          1: {
             id: 1,
             email: "demo@demouser.com",
             hashPass: "password",
             zipCode: 53703
             }
          ```
      - games: 
          ```
          1: {
              id: 1,
              name: "Mario Party 2",
              consoleID: 2
             }
          ```
      - requests: 
         ```
          1: {
              id: 1,
              gameId: 1,
              userRequestId: 2,
              userLibraryId: 1,
              requestStatus: "pending"
             }
          ```
      - reviews:
          ```
          1: {
              id: 1,
              gameId: 1,
              userId: 1,
              rating: 5,
              comments: "Love this game!"
             }
          ```
      - library:
          ```
          1: {
              id: 1,
              gameId: 1,
              userId: 1
             }
          ```
      - consoles:
          ```
          1: {
              id: 1,
              name: "N64"
             }
          ```
}