Welcome to the sql-pg wiki!

## The principles behind the project

* The project is focused to be only a query builder and compatible to `pg` as database driver
  * Because of security reasons an own `.query()` is provided. It's only used to check if the `client` is set and the query was build with the sql tag
  * For convenience the CRUD methods are provided doing more than only building the query by executing it and extract the important information from the response object
  * For migrations [knex](https://knexjs.org/#Migrations) is recommended
* Write an query should be as near as possible to native SQL
* Secure by default. Using the SQL Tag together with the own `.query()` makes it nearly impossible to have SQL Injection issues
* Easy to use
* Easy to automatically test, only if automatic tests are easy to write, a high coverage of the library and inside in the projects can be achieved
* Small
* Open for extensions. Own Tag Helpers can be written easily. That was a trade off, because that is also the only way to get issues with SQL Injections if added Tag Helpers aren't secure