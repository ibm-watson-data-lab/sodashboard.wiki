There are no official reports as such, but if you're asked the question:

- how many questions have we triaged?
- how many of those have we answered?
- who answers questions?
- who answers the most questions?

here's how to find out.

## Running reports

Log into the `sodashboard`. In the web page, open up the developer tools. As this is built with PouchDB, every user has a copy of the whole database, so reports can be run locally:

## Question and answered count

```js
var f1 = function(doc) {  if (doc.type=='question') { emit( doc.answered? doc.answered: false, null) }};
db.query({map:f1, reduce:"_count"}, {}).then(console.log);
```

## Distinct users / leaderboard

```js
var f2 = function(doc) {  if (doc.type=='question' && doc.answered) { emit( doc.answered_by_name, null) }}
db.query({map:f2, reduce:"_count"}, { group:true }).then(console.log)
```
