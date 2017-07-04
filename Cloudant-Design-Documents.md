The dashboard requires some design documents to present to create indexes used to extract tickets by user, all tickets ordered by time and unassigned tickets.

## Creating the Design Document

In the Cloudant dashboard, select the "so" database and select "New Document". Cut and paste the JSON below:

```js
{
  "_id": "_design/dashboard",
  "views": {
    "alltickets": {
      "map": "function(doc) {\n  if (doc.question) {\n    emit(doc.question.creation_date, null);\n  }\n}"
    },
    "mytickets": {
      "map": "function(doc) {\n  if (doc.question && \n     (typeof doc.rejected === 'undefined' || doc.rejected === false) && \n     (typeof doc.answered === 'undefined' || doc.answered === false) &&\n     doc.owner !== null) {\n    emit(doc.owner, null);\n  }\n};"
    },
    "unassignedtickets": {
      "map": "function(doc) {\n  if (!doc.rejected && !doc.answered && doc.owner === null) {\n    emit(doc.question.creation_date, null);\n  }\n}"
    }
  },
  "language": "javascript"
}
```