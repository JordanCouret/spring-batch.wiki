# Complete Ex1Configuration.class

## Goal
Input : A csv file with one student
Output expected : The user should be insert in the database


## Exercise
* Read and parse the file ex1.csv with an InputReader (StudentCsv)
  * Don't forget the @StepScope on your Bean (if you want to read something from the jobParameters)
* Process and validate items from the CSV with the SpringValidator and return a new StudentBdd
* Write the model in the database
* Complete the existing Job (ex1Job) with a chunk step containing this reader, processor and writer.


## How validate ? 
Ex1Tests.class