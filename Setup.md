# JSON DB
## 1.2.0

## Creating Initial Database:
```js
const jdb = require("@betadv/json-db");

const db = new jdb();
// OPTIONS: { path: "./database.json", liveDB: false / true }
// ALLOWS CUSTOM PATH
// LIVE DB MAY ALLOW THE DATABASE TO CORRUPT EASIER
```