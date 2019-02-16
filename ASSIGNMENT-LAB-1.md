Lab Members:

Christian Skinner(20)

Gustavo Vilchez(23)

This Lab was split up by Gustavo taking ownership of questions 1 - 4 of the lab while Christian took ownership of questions 5 and 6. 

# Question1 
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q1_CODE.jpg)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q2_CODE.jpg)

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

![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q2_CODE.jpg)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q2_OUTPUT.jpg)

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

![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q3_CODE.jpg)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q3_OUTPUT.jpg)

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

#Question 4 

![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q4_CODE.jpg)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/Q4_OUTPUT.jpg)

## Requesting to input the string:
`string = input('Please, type the string that you want to search in for the longest unique string: ') `
## Obtaining the longest substring:
def longest_substr(string):
## Creating factorial variables:
  `last_search = {} `

  `longest_search = 0`

  `longest_position = 0`

 ` starting_pos = 0`

  `curr_length = 0`
## Requesting to start searching by substrings:
 ` for k, c in enumerate(string):  ` 

   ` l = last_search.get(c, -1)`

   ` if l < starting_pos:  #Indicating to continue if there is no repetition`

    `    curr_length += 1`
   ` else:`
## Checking if it is the longest search:
      `  if curr_length > longest_search:`

           ` longest_position = starting_pos`

           ` longest_search = curr_length`
## Remmoving the repeated characters:
       ` curr_length -= l - starting_pos  `

       ` starting_pos = l + 1`
## Updating the last substring review:
    `last_search[c] = k `

`  if curr_length > longest_search:`

   ` longest_position = starting_pos`

   ` longest_search = curr_length`

 ` return string[longest_position:longest_position + longest_search]`
## Obtaining the number of max characters: Defining a total number of characters (maximum):
`characters = 1000 `
## Creating the function to search for the longest string:
`def longest_str(string):`
 
   ` n = len(string)`
## Defining the length of the substring reviewed:
   ` length_substr = 1  ` 
## Defining the length of the substring with maximum length:
   ` length_all = 1 `
## Defining the previous substring reviewed:
    `prev_index = 0  `

   ` i = 0`

   ` reviewed = [-1] * characters`

   ` reviewed[ord(string[0])] = 0`
## Search for each character one by one in the string:
    `for i in range(1, n):  `
  
       ` prev_index = reviewed[ord(string[i])]`
## Checking that the current character is not part of the selected substring:
        `if prev_index == -1 or (i - length_substr > prev_index): `

           ` length_substr += 1`
## Update whether the current character is present in the substring selected:
       ` else: `

           ` if length_substr > length_all: #Checking whether the former substring was longer than the max length obtained`

               ` length_all = length_substr`

                `length_substr = i - prev_index`
## Updating the index of current character:
        `reviewed[ord(string[i])] = i `
## Comparing the length of current substring with max substring obtained:
   ` if length_substr > length_all: `

       ` length_all = length_substr`

    `return length_all`
## Printing final result:
`print ("\nFrom the string provided, the longest non-repeating substring and its length are: " + str(longest_substr(string)) + ', ' +  str(longest_str(string))) #priting the final result`


# Question 5

![](https://github.com/clszz6/CSEE5590_Lab/blob/master/question5/q5-1.png)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/question5/q5-2.png)

## Description
For this problem a user will be able to enter in flight passenger information and pick a flight that they want to book. The program will display flight information, the user will book their flights, and then the final flight information will be displayed at the end showing the pilot, pilots license, passengers, confirmation number, airline, gate, and destination. Person was a base class, Flight was a base class, License was a base class Employee inherited from Person, Pilot Inherited from Person, and Passenger inherited from Person. The booking system simply prints out information, loops though for the user to pick the flights, and prints out the final information. 

# Question 6

![](https://github.com/clszz6/CSEE5590_Lab/blob/master/question6/q6code.png)
![](https://github.com/clszz6/CSEE5590_Lab/blob/master/question6/q6output.png)

## Description 
For this problem we used requests and beautiful soup. First was requesting the wikipedia page and parsing through it to find the table. We kept parsing through to get to the rows and then we extracted the state and the capital. From there we created a txt file and wrote the state and capitals to it. 

