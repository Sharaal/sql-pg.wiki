Welcome to the sql-pg wiki!

The package is highly inspired by [slonik](https://www.npmjs.com/package/slonik) and the article having a critical look at [knex](https://www.npmjs.com/package/knex):

https://medium.com/@gajus/stop-using-knex-js-and-earn-30-bf410349856c

Special thanks to [gajus](https://github.com/gajus).

I also wrote an own article which describes more reasons why these project was started:

http://blog.sharaal.de/2019/03/12/knex-vs-alternatives.html

## The principles behind the project

There was some criteria I had in mind setting up these project:

* The project is focused to be a query builder compatible to `pg`. For convenience methods are provided and because of security reasons an own `.query()` is provided. But they are optional and the SQL Tag can also be used directly with `pg`'s `.query()`
* Write an query should be as near as possible to native SQL
* Secure by default. Using the SQL Tag together with `sql.query()` makes it nearly impossible to have SQL Injection issues
* Easy to use
* Easy to automatically test, only if automatic tests are easy to write, a high coverage of the library and inside in the projects can be achieved
* Small
* Open for extensions. Own Tag Helpers can be written easily. That was a trade off, because that is also the only way to get issues with SQL Injections if added Tag Helpers aren't secure