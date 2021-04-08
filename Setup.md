# EASY DB - Setup

```js
const jdb = require("@betadv/json-db");

const db = new jdb(options); // ALL OPTIONS OPTIONAL
/*
AVAILABLE OPTIONS: 
{ 
  path: "./database.json", // MAKES THE DATABASE GO TO THE SPECIFIC PATH
  encrypt: true / false, // ENCRYPT IS SELF EXPLANATORY (DEFAULTS TO "TRUE") (ALLOWS ENCRYPTED DATABASE) (EXTENSION MUST BE ".DV") (FOR JSON EXTENSION MUST BE ".JSON")
  liveDB: false / true, // LIVE DB MAY MAKE THE DB SLOWER (ONLY FOR JSON DB)
  beautify: false / true, // BEAUTIFY MAKES THE DATABASE FORMATTED IF ON (DEFAULTS TO "FALSE") (ONLY FOR JSON DB)
  autoLoad: true / false // AUTO LOAD DATABASE, INFO BELOW
}
*/

/*
POSSIBLE EVENTS:
db.on("readu", e => {
console.log(e.message);
});
CONTENT: { code: 'LLD1x1', message: 'DB Loaded Successfuly.' }
*/

/*
db.load(); // IF AUTO LOAD NOT ON (ANY FUNCTION USED WHEN NOT LOADED WON'T WORK, IT WILL NOTIFY YOU)
*/
```