```javascript
const table = 'users'

const result = await sql.query(sql`
  SELECT "*" FROM ${sql.table(table)}
`)

// text: SELECT "*" FROM "users"
// parameters: []
```

It's also possible to define a schema by giving `table` as array, e.g.:

```javascript
const schema = 'account'
const table = 'users'

const result = await sql.query(sql`
  SELECT "*" FROM ${sql.table([schema, table])}
`)

// text: SELECT "*" FROM "account"."users"
// parameters: []
```

If all tables are in the same schema, there is also the option `sql.defaultSchema`.