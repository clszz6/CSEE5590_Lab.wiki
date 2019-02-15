# This is question 4 with description:

## Requesting to input the string
string = input('Please, type the string that you want to search in for the longest unique string: ') 
#Obtaining the longest substring
def longest_substr(string):
  last_search = {} #Creating factorial variables
  longest_search = 0
  longest_position = 0
  starting_pos = 0
  curr_length = 0
  for k, c in enumerate(string):   #Requesting to start searching by substrings
    l = last_search.get(c, -1)
    if l < starting_pos:  #Indicating to continue if there is no repetition
        curr_length += 1
    else:
        if curr_length > longest_search:  # Checking if it is the longest search
            longest_position = starting_pos
            longest_search = curr_length
        curr_length -= l - starting_pos  #Remmoving the repeated characters
        starting_pos = l + 1
    last_search[c] = k #Updating the last substring review
  if curr_length > longest_search:
    longest_position = starting_pos
    longest_search = curr_length
  return string[longest_position:longest_position + longest_search]
characters = 1000 #Obtaining the number of max characters: Defining a total number of characters (maximum)
def longest_str(string): #Creating the function to search for the longest string
    n = len(string)
    length_substr = 1    #Defining the length of the substring reviewed
    length_all = 1 #Defining the length of the substring with maximum length
    prev_index = 0  #Defining the previous substring reviewed
    i = 0
    reviewed = [-1] * characters
    reviewed[ord(string[0])] = 0
    for i in range(1, n):    #Search for each character one by one in the string
        prev_index = reviewed[ord(string[i])]
        if prev_index == -1 or (i - length_substr > prev_index): #Checking that the current character is not part of the selected substring
            length_substr += 1
        else: #Update whether the current character is present in the substring selected
            if length_substr > length_all: #Checking whether the former substring was longer than the max length obtained
                length_all = length_substr
                length_substr = i - prev_index
        reviewed[ord(string[i])] = i #Updating the index of current character
    if length_substr > length_all: #Comparing the length of current substring with max substring obtained
        length_all = length_substr
    return length_all
print ("\nFrom the string provided, the longest non-repeating substring and its length are: " + str(longest_substr(string)) + ', ' +  str(longest_str(string))) #priting the final result
