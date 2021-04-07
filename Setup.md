# EASY DB - Setup

```js
const jdb = require("@betadv/json-db");

const db = new jdb();
// OPTIONS: { path: "./database.json", encrypt: true / false, liveDB: false / true, beautify: false / true }
// PATH MAKES THE DATABASE GO TO THE SPECIFIC PATH
// ENCRYPT IS SELF EXPLANATORY (DEFAULT TO "TRUE") (ALLOWS ENCRYPTED DATABASE) (EXTENSION MUST BE ".DV") (FOR JSON EXTENSION MUST BE ".JSON")
// BEAUTIFY MAKES THE DATABASE FORMATTED IF ON (DEFAULT "FALSE") (ONLY FOR JSON DB)
// LIVE DB MAY ALLOW THE DATABASE TO CORRUPT EASIER (ONLY FOR JSON DB)
```