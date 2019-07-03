```javascript
const table = 'users'

const result = await sql.query(sql`
  SELECT "*" FROM ${sql.table(table)}
`)

// text: SELECT "*" FROM "users"
// parameters: []
```