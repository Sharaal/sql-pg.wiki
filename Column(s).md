```javascript
const columns = ['id', 'email']

const result = await sql.query(sql`
  SELECT ${sql.columns(columns)} FROM "users"
`)

// text: SELECT "id", "email" FROM "users"
// parameters: []
```

If the parameter is an object (e.g. a user) the keys of the object will be used:

```javascript
const user = { id: 'id', email: 'email' }

const result = await sql.query(sql`
  SELECT ${sql.columns(user)} FROM users
`)

// text: SELECT "id", "email" FROM "users"
// parameters: []
```