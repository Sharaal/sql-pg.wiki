The return value is the count of the rows affected by the delete located in `result.rowCount` of the `pg` result object.

```javascript
const rowCount = await sql.delete(
  'users',
  { name: 'name' }
)

// text: DELETE FROM "users" WHERE "name" = $1
// parameters: ['name']
```