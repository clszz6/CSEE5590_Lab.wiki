# This is question 4 with description:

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
