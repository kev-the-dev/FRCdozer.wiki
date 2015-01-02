# Game JSON format
* JSON response root object
 * _id : a unique [MongoDB ObjectId](http://docs.mongodb.org/manual/reference/object-id/) for identifiying this game, automaticaly assigned when creating the game
 * _v: automaticly assigned by Mongoose, for keeping track of revisions
 * Name: A short string name for this game Ex: "AerialAssistTeam4118"
 * Description: a longer string for describing the game, who created it, what is is being used for, etc
 * teams: an Array of  [[team objects|JSON-format#team-json-format]] to store information on the teams that data will be recorded on
 * submissions: an Array of [[submission objects|JSON-format#submission-json-format]], which are the scoring of one robot within one match
```json
{
   "_id":"5495eb1b46fea7c15102dc7f",
   "name":"Demo",
   "description":"Just a demonstration of game features",
   "__v":98,
   "teams":[
      {
         "team":4118,
         "name":"Roaring Riptide",
         "_id":"54a4a847f40f71f755b75e34",
         "notes":"test notes"
      }
   ],
   "submissions":[
      {
         "match":"qual1",
         "team":4118,
         "elements":{
            "HighGoals":3,
            "HotGoalDetection":false,
            "LowGoals":1,
            "Assists":0,
            "Truss":0,
            "BlockedAssist":0,
            "BlockedGoal":1,
            "Fouls":0
         },
         "_id":"54a35f4ff69ca9701b022f9b"
      }
   ],
   "calc":[
      {
         "name":"Total",
         "_id":"5495ec85d232aa31526d6de7",
         "elements":[
            {
               "name":"HighGoals",
               "worth":25,
               "_id":"5495ec85d232aa31526d6de8"
            },
            {
               "name":"Fouls",
               "worth":-10,
               "_id":"5497cd6c8970f54f42dfd724"
            },
            {
               "name":"HotGoalDetection",
               "worth":10,
               "_id":"5497cd6c8970f54f42dfd723"
            }
         ]
      }
   ],
   "game":[
      {
         "name":"HighGoals",
         "type":"Number",
         "_id":"5495ec85d232aa31526d6de6"
      },
      {
         "name":"Fouls",
         "type":"Number",
         "_id":"5497cd6c8970f54f42dfd718"
      },
      {
         "name":"HotGoalDetection",
         "type":"Boolean",
         "_id":"5497cd6c8970f54f42dfd717"
      },
      {
         "name":"Comment",
         "type":"String",
         "_id":"5497cd6c8970f54f42dfd716"
      }
   ]
}
```
# Submission JSON format
* root response json object
 * match: a string to describe what match is being scored in this submission. It is up to scorers to decide format of this string. Suggestions are: qual6, quater1match2, semi1match1, final1, etc
 * team: a number of what [[team|JSON-format#team-json-format]]'s robot is being scored in this submission
 * elements: an object containing key:value pairs for what game element is being scored and its value (Number, Boolean, or String)
    * ex: "HighGoals" : 8
    * ex: "Legit" : true
    * ex: "Comments" : "Not bad, really getting better!"
 * _id: assigned by backend to uniquely identify this submission for other requests
```json
{
   "match":"qual1",
   "team":4118,
   "elements":{
      "HighGoals":3,
      "HotGoalDetection":false,
      "LowGoals":1,
      "Assists":0,
      "Truss":0,
      "BlockedAssist":0,
      "BlockedGoal":1,
      "Fouls":0
   },
   "_id":"54a35f4ff69ca9701b022f9b"
}
```
# Team JSON format
* JSON response root object
   * _id : a unique [MongoDB ObjectId](http://docs.mongodb.org/manual/reference/object-id/) for identifiying this team within its game, automaticaly assigned when creating the team
   * _v: automaticly assigned by Mongoose, for keeping track of revisions
   * team: a Number that corrosponds to the FRC number for this team, how team is identified
   * name: a String for the common name for that team, Ex: The Cheesy Poofs
   * notes: a String for scouting notes collected about the team Ex: "Steller defense"
```json
{
   "team":4118,
   "name":"Roaring Riptide",
   "_id":"54a4a847f40f71f755b75e34",
   "notes":"test notes"
}
```
