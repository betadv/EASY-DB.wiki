# JSON DB - Checking if Has Data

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