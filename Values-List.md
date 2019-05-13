```javascript
const valuesList = [
  ['emailA', 'nameA'],
  ['emailB', 'nameB']
]

const result = await sql.query(sql`
  INSERT INTO users (email, name) VALUES ${sql.valuesList(valuesList)}
`)

// text: INSERT INTO users (email, name) VALUES ($1, $2), ($3, $4)
// parameters: ['emailA', 'nameA', 'emailB', 'nameB']
```

If the parameter is an array of objects (e.g. list of users) the values of the objects will be used:

```javascript
const users = [
  { email: 'emailA', name: 'nameA' },
  { email: 'emailB', name: 'nameB' }
]

const result = await sql.query(sql`
  INSERT INTO users (email, name) VALUES ${sql.valuesList(users)}
`)

// text: INSERT INTO users (email, name) VALUES ($1, $2), ($3, $4)
// parameters: ['emailA', 'nameA', 'emailB', 'nameB']
```