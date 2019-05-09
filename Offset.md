```javascript
const offset = 20

const result = await sql.query(sql`
  SELECT * FROM users LIMIT 5 ${sql.offset(offset)}
`)

// text: SELECT * FROM users LIMIT 5 OFFSET 20
// parameters: []
```