This page contains a breakdown on the code architecture.
You can learn more about the individual parts here.

## General Overview

The software uses MVC, its largely broken into two sections: Authoring and Performing.
The Authoring section handles authoring questions and creating tasks.
The Performing section handles performing tasks, mainly answering questions.

Both sections make use of the Questions Controller. This controller deals with interactions and logic applicable to Questions. So when the author section wants to create a new question, it asks the question controller to insert it. when the perform section wants to perform a task which needs a certain question, it gets it from the question controller. 
The main reasoning for this is Separation of Concerns, which allows for the questions to be accessed in different ways if needs be in the future. For example, if the user just wants to see all the available questions then they are neither performing or authoring, so it doesn't make sense to do that this behaviour from those sections.

## IQuestionInserter

Interface class. Guarantees implementations have an insert method and can be used to insert questions.

## IQuestionRetriever

Interface class. Guarantees implementations have a retrieve method and can be used to retrieve questions.

## Questions Controller

Currently the question controller retrieves and inserts questions. 
It has two private properties: an IQuestionInserter and an IQuestionRetriever.
It has two public methods: Insert() and Retrieve()

Insert(string) calls the insert(string) method of whatever implementation of IQuestionInserter is being used.
Retrieve() calls the retrieve method of whatever implementation of IQuestionRetriever is being used.

Both of these return a string.
Insert(string) returns the value (string) which was inserted.
Retrieve() returns the value stored.

Indication of failure for both is currently unimplemented. Probably will be by throwing an exception.

The current default implementations of IQuestionInserter and IQuestionRetriever is a database proxy class.
 
## DatabaseProxy Class

The database proxy class resides in the Proxys folder.
It implements IQuestionInserter and IQuestionRetriever in terms of a SQL database.
This means that its implementation of IQuestionInserter will execute a typical SQL statement (insert question into questions) in order to insert the question into the database. 

Likewise, its implementation of IQuestionRetriever executes a SQL statement to get the question using the question ID from the database.
