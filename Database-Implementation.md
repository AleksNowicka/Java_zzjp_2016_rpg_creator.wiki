[Home](https://github.com/AleksNowicka/Java_zzjp_2016_rpg_creator/wiki)
***
We've used:
* [SQLite](https://www.sqlite.org/)
* [JDBC](http://www.oracle.com/technetwork/java/javase/jdbc/index.html)

### SQLite

It's a light-weight relative database. We've used it mostly because it's all in one file that is located in applications project itself.
Implementation purely on database side is in details [here](https://github.com/AleksNowicka/Java_zzjp_2016_rpg_creator/wiki/Database-Structure).

### JDBC

It's a library that we injected as dependency into project from maven central repository. It holds implementation of classes responsible for connecting to database.
Every query in JDBC is passed simply as a string, there are no wrappers for it whatsoever. In order to maintain clean code and avoid unnecessary errors that would be difficult to find, we've created QueryBuilder class. All queries are built in there based on the parameters we pass and what type of query we need.

### Code structure

We've created one class for each database table, which means there are classes:
* User - keeps data about currently active (logged in) user. Including his/her groups and characters
* Group - represents one row from Groups table
* Character - represents one row from Characters table

They all extend BaseDatabaseEntity.
And the last class is simply DataBase class that physically connects with database. 