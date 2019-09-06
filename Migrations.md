## Client

The Script will take the connection string from the environment variable `DATABASE_URL`. 

Alternatively it's possible to create a `pg.js` file which exports the client instance. In this case it's recommended to use this file also for the initialisation of the `sql-pg` instance:

```javascript
;(async () => {
  const clientPath = path.join(process.cwd(), 'pg.js')
  const client = require(clientPath)

  await client.connect()

  const sql = require('sql-pg')({ client })
})()
```

## Directory

The migration files needs to be in the directory `migrations`.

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

The name of the migration files needs to start with a number and can have also a name, e.g. `201908221621-create-table-users(.sql/.js)`. The numbers of all migration files needs to be in an ascending order to get executed in the right order.

## CLI Command

For local usage `dotenv` can be preloaded, e.g.:

```json
{
  "scripts": {
    "migrate": "npx migrate",
    "migrate:local": "npx -n='-r dotenv/config' migrate"
  }
}
```

If the npm package `debug` is installed, it will be used and all outputs are labeled with `migrate`. Otherwise `console.log` is used.

## Table

The migration script will create and maintain the table `migrations` to check which migration files are already executed.