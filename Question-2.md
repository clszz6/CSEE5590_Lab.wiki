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
 