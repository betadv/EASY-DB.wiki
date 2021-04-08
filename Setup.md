# EASY DB - Setup

```js
const jdb = require("@betadv/json-db");

const db = new jdb();
// OPTIONS: { path: "./database.json", encrypt: true / false, liveDB: false / true, beautify: false / true }
// PATH MAKES THE DATABASE GO TO THE SPECIFIC PATH
// ENCRYPT IS SELF EXPLANATORY (DEFAULTS TO "TRUE") (ALLOWS ENCRYPTED DATABASE) (EXTENSION MUST BE ".DV") (FOR JSON EXTENSION MUST BE ".JSON")
// BEAUTIFY MAKES THE DATABASE FORMATTED IF ON (DEFAULTS TO "FALSE") (ONLY FOR JSON DB)
// LIVE DB MAY MAKE THE DB SLOWER (ONLY FOR JSON DB)
```