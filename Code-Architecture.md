This page contains a breakdown on the code architecture.
You can learn more about the individual parts here.

# General Overview

The software uses MVC, its largely broken into two sections: Authoring and Performing.
The Authoring section handles authoring questions and creating tasks.
The Performing section handles performing tasks, mainly answering questions.

Both sections make use of the Questions Controller. This controller deals with interactions and logic applicable to Questions. So when the author section wants to create a new question, it asks the question controller to insert it. when the perform section wants to perform a task which needs a certain question, it gets it from the question controller. 
The main reasoning for this is Separation of Concerns, which allows for the questions to be accessed in different ways if needs be in the future. For example, if the user just wants to see all the available questions then they are neither performing or authoring, so it doesn't make sense to do that this behaviour from those sections.

# Interfaces

All interfaces can be found in the interfaces folder.

## IQuestionInserter

Interface class. Guarantees implementations have an insert method and can be used to insert questions.

## IQuestionRetriever

Interface class. Guarantees implementations have a retrieve method and can be used to retrieve questions.

## ICategoryRetriever

Interface class. Guarantees implementations have a (string) retrieveCategory method and a (int) retrieveCategoryID method which can be used to retrieve information about a questions category.

# Controllers 

## Questions Controller

Currently the question controller retrieves and inserts questions. 
It has private properties: 
-an IQuestionInserter 
-an IQuestionRetriever.
-an ICategoryRetriever

It has public methods: 
-Insert(QuestionModel:question)
-Retrieve(int:id)
-RetrieveCategory(int:id)
-RetrieveCategory(string:name)

Insert(string) calls the insert(string) method of whatever implementation of IQuestionInserter is being used.
Retrieve() calls the retrieve method of whatever implementation of IQuestionRetriever is being used.

Both of these return a string.
Insert(string) returns the value (string) which was inserted.
Retrieve() returns the value stored.

Indication of failure for both is currently unimplemented. Probably will be by throwing an exception.

The current default implementations of IQuestionInserter and IQuestionRetriever is a database proxy class.
 
# Other

## DatabaseProxy Class

The database proxy class resides in the Proxys folder.
It implements IQuestionInserter, IQuestionRetriever and ICategoryRetriever in terms of a SQL database.
This means that its implementation of IQuestionInserter will execute a typical SQL statement (insert question into questions) in order to insert the question into the database. 

Likewise, its implementation of IQuestionRetriever executes a SQL statement to get the question using the question ID from the database.

It's functionality for retrieving the category, either by name [returning the Id] or by Id [returning the name], is similar to how a question is retrieved. (Select Category from Categories where CategoryID = id).

There are three general functions used in the class which are mainly there to lessen code duplication.
These are openConnection, talkToDB, and closeConnection.

openConnection and closeConnection do as you can imagine: open and close the database connection and have code to handle any exceptions thrown (although currently they just rethrow them, the plan in the future is to log them and redirect the user).
talkToDB is similar, it is more generic and takes a sqlcommand and a generic type for storing the result in. Then it executes the sql, stores the result in the passed in out variable, and exits. It largely has code for handling various exceptions. Currently they just rethrow the exceptions with future plans to log them and redirect the user unless a more appropriate action can occur.

The rest of the functions are implementations of the interface following the general pattern of:

openConnection()
Set up sql command with sql statement and connection, add parameters
TalkToDB<result_type>(sql command, out result);
closeConnection()

# Models

## TaskModels

### QuestionModel

Contains properties associated with a question, namely:
-Question: string, the text representation of the question
-Category: string, the name of the category
-CategoryID: int, the id of the category
