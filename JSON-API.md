| Request type       | Description   |
| ------------- |:-------------:|
|  **GET** | returns the game corresponding to **:id** in [[game json format|JSON-format#game-json-format]] |
| **PUT** | request should include edits to the game with **:id** in [[game json format|JSON-format#game-json-format]], response is edited game is successfully changed |
| zebra stripes | are neat      |


## /game/:id
_Where **:id**  is MongoDB ObjectID that corresponds to a game in the database_
* **GET** returns the game corresponding to **:id** in [[game json format|JSON-format#game-json-format]]
* **PUT** request should include edits to the game with **:id** in [[game json format|JSON-format#game-json-format]], response is edited game is successfully changed
* **DELETE** removes game with **:id**, returns status 200 if removed successfully

***

## /game/:name
_Where **:name**  is value of the "name" property of any game object in the database_
* **GET** returns the game corresponding to **:name** in [[game json format|JSON-format#game-json-format]], the id from this response can than be used for other API requests regarding this game

***

## /game
* **POST** if request includes a game in [[game json format|JSON-format#game-json-format]], creates that game in database and returns in in the response

***

## /game/:id/sub
_Where **:id**  is MongoDB ObjectID that corresponds to a game in the database_
* **GET** returns an array of all submissions in the game with **:id** in [[submission JSON format|JSON-format#submission-json-format]]
* **POST** if request includes a submission in [[submission JSON format|JSON-format#submission-json-format]], adds it to database under game with **:id** and returns it in the response

***

## /game/:id/sub/:subID
_Where **:id**  is MongoDB ObjectID that corresponds to a game in the database and **:subID**  is MongoDB ObjectID that corresponds to a submission in that game_
* **GET** returns the submission with **:subID** in [[submission JSON format|JSON-format#submission-json-format]]
* **PUT** if request is in [[submission JSON format|JSON-format#submission-json-format]], edits submission with **subID** and returns the changed submission in response
* **DELETE** removes submission with **subID** and returns response with status 200 if removed successfully

***

## /game/:id/team/:teamID
_Where **:id**  is MongoDB ObjectID that corresponds to a game in the database and **:teamID**  is MongoDB ObjectID that corresponds to a submission in that game_
* **GET** returns the team with **:teamID** in [[team JSON format|JSON-format#team-json-format]]
* **PUT** if request is in [[team JSON format|JSON-format#team-json-format]], edits team with **teamID** and returns the changed team in response
* **DELETE** removes team with **teamID** and returns response with status 200 if removed successfully

***

## /game/:id/team
_Where **:id**  is MongoDB ObjectID that corresponds to a game in the database_
* **GET** returns an array of all teams in the game with **:id** in [[team JSON format|JSON-format#team-json-format]]
* **POST** if request includes a team in [[team JSON format|JSON-format#team-json-format]], adds it to database under game with **:id** and returns it in the response