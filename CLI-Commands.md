Commands that can be run from the root of the project after `npm install` has been run.

|Command|Runs|Description|
|-|-|-|
|`db:generate`|`node db/build-db.js`|Creates database from JSON files|
|`data:generate`|`node data/build-data.js`|Creates JSON files|
|`start`|`nodemon app.js`|Starts bangazon server|