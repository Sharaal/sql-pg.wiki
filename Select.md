The return value is `result.rows` of the `pg` result object.

## All columns

```javascript
const users = await sql.select(
  'users',
  { name: 'name' }
)

// text: SELECT "*" FROM "users" WHERE "name" = $1
// parameters: ['name']
```

## Only the list of the given columns

```javascript
const users = await sql.select(
  'users',
  ['id', 'email', 'active'],
  { name: 'name' }
)

// text: SELECT "id", "email", "active" FROM "users" WHERE "name" = $1
// parameters: ['name']
```