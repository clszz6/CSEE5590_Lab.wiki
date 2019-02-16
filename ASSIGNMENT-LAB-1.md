Lab Members:

Christian Skinner(20)

Gustavo Vilchez(23)

This Lab was split up by Gustavo taking ownership of questions 1 - 4 of the lab while Christian took ownership of questions 5 and 6. 

# Question1 

## Requesting transactions:

`print('Enter your type of transaction (deposit or withdrawal) followed by the amount of money: ')`

`amount = 0`

## Allowing to input as any transactions as needed until stopped (until no transaction is entered):

`while True:`
    `transaction = input()`

## Stating when the input will terminate:
  `  if transaction == "":`

        `break`

## Stating how long the input will continue:
   ` else:`

##  Spliting the type of transaction and the amount (0 for type of transaction, 1 for amount):
`        transaction = transaction.split(" ")`

## Indicating that deposits will be added to the amount:
        `if transaction[0] == "Deposit":`

            `amount = amount + int(transaction[1])`

## Indicating that withdrawals will be substracted from the amount:
  `      elif transaction[0] == "Withdrawal":`

            `amount = amount - int(transaction[1])`

## Priting the final balance:
`print('Your remaining account balance after the transactions as above is: ' + str(amount))`

## Question 2 

# This is question 2 code with description:

## Defining the list of tuples: 
`raw_list = [( 'John', ('Physics', 80)) , ('Daniel', ('Science', 90)), ('John', ('Science', 95)), ('Mark',('Maths', 100)), ('Daniel', ('History', 75)), ('Mark', ('Social', 95))]`

## Sorting the tuples alphabetically:
`my_list = sorted(raw_list)`

## Importing the dict subclass defaultdict to allow multiple values per key:
`from collections import defaultdict`

`default = defaultdict(list)`

## Appending values to keys:
`for key,value in my_list:`

      `default[key].append(value)`

## Creating the dictionary:
`dic = dict (default)`

## Printing the dictionary:
`print(dic)`

# Question 3

## Defining the students taking Python:
`python_list = ['Sam', 'Tom', 'Ivan', 'Jill']`

## Defining the students taking Web Application:
`webapplication_list = ['Tom', 'Ivan', 'Jill', 'Ana']`

## Defining students taking both courses and not taking both courses:
`both = []`

`not_both = []`

## Defining the set of students taking Python and/or Web Application:
`python_set = set (python_list)`

`webapplication_set = set (webapplication_list)`

## Adding to the both list if students are in both lists:
`both.extend(list(python_set & webapplication_set))`

## Adding to the not_both list if students are NOT in both lists:
`not_both.extend(list(python_set - webapplication_set))`

`not_both.extend(list(webapplication_set - python_set))`

## Printing the list of students according to the courses they are taking:
`print('The students that are taking Python are: ', python_set)`

`print('\nThe students that are taking Web application are: ', webapplication_set)`

`print('\nThe students that are taking both Python and Web application are: ', both)`

`print('\nThe students that taking either Python or Web application (but not both) are: ', not_both)`
