# JSON DB
## 1.2.0

## How to Use:
### Creating Initial Database:
```js
const jdb = require("@betadv/json-db");

const db = new jdb();
// OPTIONS: { path: "./database.json" }
// ALLOWS CUSTOM PATH
```

### Adding data to the Database:
1. Any:
```js
db.set("Entry Name", "Entry Value");

// EXAMPLE
db.set("username_1", "BetaDv");
```

### Removing Data:
1. Standalone Data Removal:
```js
db.delete("Entry Name");

// EXAMPLE
db.set("user_1", { isDev:true, name:"BetaDv" });
db.delete("user_1");
// Removes the user_1 Entry.
```
2. Removing Data from Property:
```js
jd.delete("Entry Name");

// EXAMPLE
jd.set("user_1", { isDev: true, name: "BetaDv" });
jd.delete("user_1.name"); // Removes name from the user_1 Entry.
// Result:
// "user_1": { "isDev": true }
```

### Retrieving Data:
1. Getting Standalone Data:
```js
db.get("Entry Name");

// EXAMPLE
db.set("username_1", "BetaDv");
db.get("username_1");
// Result:
// BetaDv
```
2. Getting Sub-Property Data:
```js
db.get("Entry Name");

// EXAMPLE
db.set("user_1", { name: "BetaDv", info: { isStupid:true } });
db.get("user_1.info.isStupid");
// Result:
// true
```

### Adding to Data:
1. Any:
```js
db.add("Entry Name", number);
// Number Must be an Integer

// EXAMPLE
db.set("betadv", { balance: 0, status: "poor" });
db.add("betadv.balance", 200);
// Adds to My Balance 200

db.set("betadv.status", "ok");
// Changes My Status
```

### Removing From Data:
1. Any:
```js
db.remove("Entry Name", number);
// Number Must be an Integer

// EXAMPLE
db.set("betadv", { balance: 200, status: "ok" });
db.remove("betadv.balance", 200);
// Subtracts from My Balance 200

db.set("betadv.status", "poor");
// Changes My Status
```

### Checking if Has Data

1. Any:
```js
db.has("Entry Name");

// EXAMPLE
db.set("owner", "BetaDv");
db.has("owner");
// Result:
// true

db.has("not_owner");
// Result:
// false
```

### Getting Whole DB:
```js
db.all();
// You May Use: { object: true }
// As an Argument to Receive just the Object

// EXAMPLE
db.set("owner", "BetaDv");
db.all();
// Result:
// [{ key: "owner", value: "BetaDv" }]

db.all({ object: true });
// Result:
// { owner: "BetaDv" }
```