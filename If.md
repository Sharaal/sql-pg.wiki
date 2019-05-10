Sometimes it's needed to build queries dynamically depending of some conditions, e.g. select user by name:

```javascript
const name = 'raa'
const page = 0

const users = await sql.query(sql`
  SELECT email FROM users
    ${sql.if(name, sql`WHERE name LIKE ${'%' + name + '%'}`, sql.pagination(page))}
`)

// text:
//   SELECT name, email FROM users
//     WHERE name LIKE $1
// parameters: ['%raa%']
```

or if no name is given, all users are selected supported with pagination:

```javascript
const name = ''
const page = 0

const users = await sql.query(sql`
  SELECT email FROM users
    ${sql.if(name, sql`WHERE name LIKE ${'%' + name + '%'}`, sql.pagination(page))}
`)

// text:
//   SELECT name, email FROM users
//     LIMIT 10 OFFSET 0
// parameters: []
```

If the else case is omitted, nothing will be added in the falsy case.