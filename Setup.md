# JSON DB - Setup

```js
const jdb = require("@betadv/json-db");

const db = new jdb();
// OPTIONS: { path: "./database.json", liveDB: false / true, beautify: false / true }
// PATH MAKES THE DATABASE GO TO THE SPECIFIC PATH
// BEAUTIFY MAKES THE DATABASE FORMATTED IF ON (DEFAULT "FALSE")
// LIVE DB MAY ALLOW THE DATABASE TO CORRUPT EASIER
```