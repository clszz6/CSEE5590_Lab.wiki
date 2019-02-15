# This is question 3 with description:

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
