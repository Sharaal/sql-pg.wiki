It's possible to wrap multiple queries into a transaction which will be started and at the end committed. If an error is thrown, the transaction will be rollbacked.

```javascript
await sql.transaction(async () => {
  const id = await sql.insert(
    'users', 
    { name: 'Sharaal', email: 'sql-pg@sharaal.de' }
  )
  await sql.insert('audits', { action: 'USER_CREATED', id })
})
```