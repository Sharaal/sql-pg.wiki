## Directory

The migration files needs to be in the directory `migrations` in the root level of the project.

## Formats

There are two different formats for the migration files supported.

* `.sql` with plain SQL queries, e.g.:
```sql
CREATE TABLE "users" {
  "id" serial PRIMARY KEY,
  "name" VARCHAR (255) NOT NULL,
  "email" VARCHAR (255) UNIQUE NOT NULL,
  "password" CHAR (60),
  "validated" BOOLEAN DEFAULT 0
};

INSERT INTO "users" ("name", "email") VALUES ("Sharaal", "sql-pg@sharaal.de");
```

* `.js` exporting an async function getting the `client`, e.g.:
```javascript
module.exports = async client => {
  const sql = require('sql-pg')({ client })

  await sql.query(
    sql`CREATE TABLE "users" {
      "id" serial PRIMARY KEY,
      "name" VARCHAR (255) NOT NULL,
      "email" VARCHAR (255) UNIQUE NOT NULL,
      "password" CHAR (60),
      "validated" BOOLEAN DEFAULT 0
    }`
  )

  await sql.insert('users', { name: 'Sharaal', email: 'sql-pg@sharaal.de' })
}
```

## Filename

The name of the migration files needs to start with a number and can have also a name, e.g. `201908221621-create-table-users.sql`.The numbers of all migration files needs to be in an ascending order to get executed in the right order.

## CLI Command

The migrate script use the environment variable `DATABASE_URL` to connect to the database. For local usage `dotenv` can be preloaded, e.g.:

```json
{
  "scripts": {
    "migrate": "npx migrate",
    "migrate:local": "npx -n='-r dotenv/config' migrate"
  }
}
```