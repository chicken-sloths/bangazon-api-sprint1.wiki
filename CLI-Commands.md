Commands that can be run from the root of the project after `npm install` has been run.

|Command|Runs|Description|
|-|-|-|
|`npm db:generate`|`node db/build-db.js`|Creates database from JSON files|
|`npm data:generate`|`node data/build-data.js`|Creates JSON files|
|`npm start`|`nodemon app.js`|Starts bangazon server `PORT=8080` (unless specified in `.env`), refreshing on every save file|
|`node app.js`|`node app.js`|Starts bangazon server `PORT=8080` (unless specified in `.env`), does not refresh|
|`PORT=[PORT#] npm start`|`PORT=[PORT#] nodemon app.js`|Starts bangazon server with specified `PORT#`|