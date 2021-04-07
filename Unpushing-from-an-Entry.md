# EASY DB - Pushing to an Array

```js
db.unpush("Entry Name", content);
// Content can Be Anything That Exists in the Array

// EXAMPLE
db.set("betadv", { stuff: ["PC", "Tablet" "Phone"] });
db.unpush("betadv.stuff", "TABLET");
// Result:
// ["PC", "Phone"]
```