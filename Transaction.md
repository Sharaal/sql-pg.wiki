It's possible to wrap multiple queries into a transaction which will be started and at the end committed. If an error is thrown, the transaction will be rollbacked.

```javascript
await client.transaction(async () => {
  const email = 'email'
  const name = 'name'
  const id = await sql.insert(
    'users',
    { email, name }
  )
  await sql.insert(
    'audits',
    { 
      type: 'user registration', 
      message: `user with e-mail "${email}" and name "${name}" is registered with the ID ${id}` 
    }
  )
})
```