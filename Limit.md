```javascript
const limit = 5
const fallbackLimit = 15
const maxLimit = 50

const result = await sql.query(sql`
  SELECT * FROM users ${sql.limit(limit, { fallbackLimit, maxLimit })}
`)

// text: SELECT * FROM users LIMIT 5
// parameters: []
```

The default fallbackLimit `10` can be changed by setting `sql.defaultFallbackLimit`.

The default maxLimit `100` can be changed by setting `sql.defaultMaxLimit`.