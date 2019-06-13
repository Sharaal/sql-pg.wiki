## any/manyOrNone, many

If several rows needs to be selected, e.g. some validated users:

```javascript
const users = await sql.any(
  sql`SELECT "*" FROM "users" WHERE validated = true`
)
```

`manyOrNone` is an alias for `any`. 

`many` will throw an error if there is not at least one row in the result.

## oneOrNone, one

If one row needs to be selected, e.g. a specific user:

```javascript
const user = await sql.one(
  sql`SELECT "*" FROM "users" WHERE "id" = 1`
)
```

`oneOrNone` returns `undefined` instead of throwing an error if there is none row in the result.