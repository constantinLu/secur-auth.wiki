# Reasons: 
* db versioning and db migration (migrate db schema between environments)?

# What I found?
Liquibase alternatives first search: 
[https://www.saashub.com/liquibase-alternatives](https://www.saashub.com/liquibase-alternatives)
Not all of these alternatives are what we need.

### Flyway
* sth similiar to Liquibase.
[https://flywaydb.org/](https://flywaydb.org/)

# Flyway vs Liquibase

### Flyway
* Support for automated DB refactoring and versioning( through some commands: migrate, clean, info etc)
* The main command is named migrate and does exactly what database refactoring is all about: it looks in a specified folder full of sql scripts (each with a version number in the file name) and checks which of these scripts has already been applied to the target database. It then executes those scripts that have not yet been applied. In case of inconsistencies, e.g. when a script that has already been applied has been changed in the meantime, Flyway aborts processing with an error message.
* you can create migration scripts in **SQL** and **Java**.

### Liquibase
* Instead of SQL scripts, supports migration scripts in **XML**, **YAML** and **JSON** format.
* When executed, Liquibase automatically applies all scripts that have not yet been applied and stores the metadata for all applied scripts in a special database table - very similar to Flyway. Also very similar to Flyway, Liquibase can be called via command line, build tools or directly via its Java API.

### Conclusion:

* Both support DB migration(refactoring) and versioning. You will always know which version of the database schema you are dealing with and if it matches to the version of your software.
* Both are integrated in Maven build scripts and in the Spring Boot ecosystem. 
* With Liquibase you can introduce a layer of abstraction by using XML, YAML or JSON to define DB changes. So, it is better suited to be used in a software product that is installed in different environments with different underlying DB technologies. 
* Flyway uses SQL to define DB change. If you want to have full control over your SQL, however, Flyway is the tool of choice since you can change the database with fully tailored SQL or even Java code.

+------------------------------------+------------------+--------+--+                                                       
|              Feature               |    Liquibase     | Flyway |  |
+------------------------------------+------------------+--------+--+
| Database Source Control/Versioning | yes              | yes    |  |
| Source Code Control Integrations   | yes              | yes    |  |
| Baseline generation                | yes              | yes    |  |
| Language used for scripts          | XML,JSON,YML,SQL | SQL    |  |
| Diff Support                       | yes              | no     |  |
| Rollback Support                   | yes              | no     |  |
| Dynamic Parameter Support          | yes              | yes    |  |
| CLI                                | yes              | yes    |  |
| Java API for integration           | yes              | yes    |  |
| Maven,gradle build tools support   | yes              | yes    |  |
|                                    |                  |        |  |
+------------------------------------+------------------+--------+--+







