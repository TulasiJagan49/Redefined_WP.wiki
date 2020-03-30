# Search Box

## Design

1. Link to /search should be seen by registered users on their home page.
2. Users can type in the ISBN number of a book, the title of a book, or the author of a book
3. After performing the search, the website will display a list of possible matching results, or some sort of message if 
   there were no matches. 
4. If the user typed in only part of a title, ISBN, or author name, the search page will find matches for those as well

## Implementation

1. The search box should be placed in the user homepage as per the website design aesthetic.
2. The table of books can be queried using "LIKE" command in SQL.
3. Then, the results can be displayed using card view provided bootstrap.
4. On clicking a result, the user should be navigated to it's respective book page.
   
## Testing 

This page will be tested using the 'unittest' module in python.

## Common Understanding