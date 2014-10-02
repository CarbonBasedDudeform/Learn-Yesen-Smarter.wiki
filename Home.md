# Learn Yesen Smarter

***

Welcome to the Learn-Yesen-Smarter wiki!

## Contents

1. [Summary](## 1. Summary)
2. [SQL Database Layout](## 2. SQL Database Layout)

***
## 1. Summary

Learn Yesen Smart is a tool aimed at automating the job of reviewing learned content using spaced repetition. 

For example, Whilst reading a book like Code Complete the user can make notes and create tasks in LYS which require the user to recall what has been read/learned. 
A task would be something such as "Describe the inheritance relationship" with the answer "Object A is an Object B". The author of the tasks would store in the graph database a pattern to be used as the answer, in this case: (Noun)->"is"->(Noun), then the program can then use NLP to map the Object's A and B onto the nouns and check the pattern is correct. The program will then determine the correctness of the answer given, and take into account when the task was last seen, and calculate when it should be next seen / it's review priority. 

## 2. SQL Database Layout
