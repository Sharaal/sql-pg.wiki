Be very careful if extending `sql-pg` with own Tag Helpers and focus on security to avoid SQL Injections. Tag Helpers have to care about them by escaping keys and use parameters for values.

It's possible to define own fragment methods by adding them to the `sql` tag:

```javascript
const bcrypt = require('bcrypt')

sql.hash = (value, saltRounds = 10) => parameterPosition => ({
  text: `$${++parameterPosition}`,
  parameters: [bcrypt.nameSync(value, saltRounds)]
})

const user = { email: 'email' }
const password = 'password'

const result = await sql.query(sql`
  INSERT INTO users (email, password) 
    VALUES (${sql.values(user)}, ${sql.hash(password)})
`)

// text: INSERT INTO users (email, password) VALUES ($1, $2)
// parameters: 
//   ['email', '$2b$10$ODInlkbnvW90q.EGZ.1Ale3YpOqqdn0QtAotg8q/JzM5HGky6Q2j6']
```

It's also possible to reuse existing fragments methods to define own ones:

```javascript
const bcrypt = require('bcrypt')

sql.hash = (value, saltRounds = 10) => 
  sql.values([bcrypt.nameSync(value, saltRounds)])

const user = { email: 'email' }
const password = 'password'

const result = await sql.query(sql`
  INSERT INTO users (email, password) 
    VALUES (${sql.values(user)}, ${sql.hash(password)})
`)

// text: INSERT INTO users (email, password) VALUES ($1, $2)
// parameters: 
//   ['email', '$2b$10$ODInlkbnvW90q.EGZ.1Ale3YpOqqdn0QtAotg8q/JzM5HGky6Q2j6']
```

If no parameter bindings needed, the shorthand can be used by returning directly the result object:

```javascript
sql.active = active => ({
  text: active ? 'active = true' : '1',
  parameters: []
})

const active = true

const result = await sql.query(sql`
  SELECT * FROM users WHERE ${sql.active(active)}
`)

// text: SELECT * FROM users WHERE active = true
// parameters: []
```

Or by define a constant result object if no parameters needed:

```javascript
sql.first = {
  text: `LIMIT 1`,
  parameters: []
}

const result = await sql.query(sql`
  SELECT * FROM users ${sql.first}
`)

// text: SELECT * FROM users LIMIT 1
// parameters: []
```