# SQL Database

This page is intended to give the reader an idea of how the SQL database is structured and how the tables are layed out.

## SQL Server 2014

The current server used in development is Microsoft's SQL Server 2014 Express Edition and therefore uses the T-SQL language.

## Table Layout

Currently there are two tables used in the database.

### 1. The Questions Table

The questions table, called just "Questions" in the database, is used to store data related to questions and it looks like this:

> |------------------------------------------|--------------------------------------|------------------------------------ |<br>
> |  QuestionID (INT, non-nullable) |  Question (VARCHAR[140]) | Category (VARCHAR[50]) |<br>
> |------------------------------------------|--------------------------------------|------------------------------------ |

* The QuestionID is used to identify the questions
* The Question Column contains the question to be displayed to the user
* The Category Column contains which category the question belongs to

### The Review Table

The review table, called just "Review" in the database, is used to store data related to when the questions should be reviewed for varying users.

|-------------------------------------|------------------------------------------|--------------------------------------------------|<br>
| UserID (INT, non-nullable) | QuestionID (INT, non-nullable) | LastTook (DateTime) | Priority (INT) |<br>
|-------------------------------------|------------------------------------------|--------------------------------------------------|

* The UserID identifies the User
* The QuestionID identifies the Question
* LastTook contains the date and time the question was last seen by the user and is used to calculate the priority
* Priority does what it says on the tin and is used to determine which questions to show (the high priority ones have a higher number)

### The User Information Table

The user information table, "Users" in the database, stores data about the users.

Currently just supports locally registered users but will probably need to be modified in the future to allow for OAuth.

|-------------------------------------|--------------------------------------|--------------------------------------|---------------------------- |<br>
| UserID (INT, non-nullable) | UserName (VARCHAR[20]) | Password (VARCHAR[50]) | Salt (VARCHAR[50]) | <br>
|-------------------------------------|--------------------------------------|--------------------------------------|---------------------------- |

* UserID is the Id of the User
* UserName is that users name that they create when registering.
* Password is their encrypted password
* Salt is part of the salt used to encrypt their passwords that is unique to that user.