## Purpose 

Once the user gets to view a page and reads its description , he/she might want to voice an opinion. For this purpose, we have provided a facility to give a rating and a text box for the user to give a review .

## Implementation - 
Route: /bookpage
Model: Reviews 

There was a requirement that one user can give a review on a particular isbn, only once. I initially wanted to have two columns for the reviews; one for isbn and one for the reviews. The email,rating and comments given by one user will be separated by a certain delimiter (that is only know to me .It will not be a common one like ";" or ":" that the user might type in the comments). But soon after designing that database, i realized that it is just a bad design. Later i decided to put in 4 columns (isbn(primary key for this table and foreign key ),email(primary key for this table and foreign key),comments and ratings.Therefore the combination of isbn and email-id is unique and can be only given once.In order to give a review, the user must be logged in(session must be created), otherwise they will be reverted to the login page. Before their review can be taken as an input, that person's email-id is checked against the database if it already exists. If it already exists,then flash message is printed on the bookpage, saying that the user can give only one review for a particular book.Otherwise, the user and review related details will be inserted into the database.In the get method of my code , i have made sure that as soon as the user selects that bookpage,previous reviews of other users will be displayed.As soon as the user gives the review and clicks on submit, then the page immediately gets refreshed and current review along with previous reviews will be displayed. **If you refresh the page after giving a review , it will give the flash message saying that "you have already given a review", which is the correct approach as POST method cant be called yet again.

## Technologies implemented:
HTML,CSS,BOOTSTRAP,PYTHON FLASK

## Ways to test:
unit testing
, flash 

## How can the reviewer verify the functionality:
Once you login, you can see a search page,where you search for books. Once you type a keyword, a page with all the search result will be displayed . Once you select a book, a book page will be displayed along with previous reviews and a facility for giving rating and comments.
***

***
