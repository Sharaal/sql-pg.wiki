```javascript
const table = 'users'
const columns = ['id', 'email']

const result = await sql.query(sql`
  SELECT ${sql.keys(columns)} FROM ${sql.key(table)}
`)

// text: SELECT "id", "email" FROM "users"
// parameters: []
```

If the parameter is an object (e.g. a user) the keys of the object will be used:

```javascript
const user = { id: 'id', email: 'email' }

const result = await sql.query(sql`
  SELECT ${sql.keys(user)} FROM users
`)

// text: SELECT "id", "email" FROM "users"
// parameters: []
```