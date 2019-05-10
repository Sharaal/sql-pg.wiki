Sometimes it's needed to build queries dynamically depending of some conditions, e.g. only select user with the name:

```javascript
const name = 'Sharaal'

const result = await sql.query(sql`
  SELECT * FROM users 
    ${sql.if(name, sql`WHERE name = ${name}`, sql.limit(10))}
`)

// text: SELECT * FROM users WHERE name = $1
// parameters: ['Sharaal']
```

or if no name is given, just the first 10 users:

```javascript
const name = ''

const result = await sql.query(sql`
  SELECT * FROM users 
    ${sql.if(name, sql`WHERE name = ${name}`, sql.limit(10))}
`)

// text: SELECT * FROM users LIMIT 10
// parameters: []
```

If the else case is omitted, nothing will be added in the falsy case.