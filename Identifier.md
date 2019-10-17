```javascript
const identifier = 'identifier'

const result = await sql.query(sql`
  CREATE TRIGGER ${sql.identifier(identifier)}
    ...
`)

// text: CREATE TRIGGER "identifier" ...
// values: []
```