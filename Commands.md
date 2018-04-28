## Commands

### Show DBs
```
show dbs
```
Lists all databases


### Show Tables
```
show tables
```
List all tables

### Switch DB
```
use db <db-name>
```
Switch from one database to another

### Check if a database exists
```
db <db-name>
```
This command is useful to check if a db exists or not

### Create new Database
```
create db <db-name>
```
Use this command to create a new database

### Create a new Table
```
db.<table-name>.create(<schema>)
```

This command creates a new table with name `<table-name>`
You can pass the schema in the parentheses. For more information about the schema, refer to the Tables wiki.

### Drop DB
```
drop db <db-name>
```
Delete a database

### Drop Table
```
db.<table-name>.drop()
```
Delete table

### Describe Table
```
db.<table-name>.describe()
```
View the schema of the table

### Exit
```
exit
```
This command will exit the program and take you back to the prompt. An alias to this is `quit`