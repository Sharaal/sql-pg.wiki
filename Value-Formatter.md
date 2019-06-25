Everywhere where values are used, the value formatter jumps in. The default one transforms all non primitive values into a JSON string.

e.g. using the value formatter in an insert to fill in additional data of the user into a JSON column:

```javascript
const id = await sql.insert(
  'users',
  { email: 'email', name: 'name', data: { example: 'example' } }
)

// text: INSERT INTO "users" ("email", "name") VALUES ($1, $2, $3) RETURNING "id"
// parameters: ['email', 'name', '{"example":"example"}']
```

The default value formatter can be overwritten by assigning one to `sql.valueFormatter`.