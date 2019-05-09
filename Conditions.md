```javascript
const user = { email: 'email', name: 'name' }

const result = await sql.query(sql`
  SELECT * FROM users WHERE ${sql.conditions(user)}
`)

// text: SELECT * FROM users WHERE "email" = $1 AND "name" = $2
// parameters: ['email', 'name']
```