### Book page display functionality
This is created by Aravind Meesala

### User Story:

When a user clicks on review button of the book he/she searched for, then it will redirect to the route /book/<isbn no.>.
Then he can see all the reviews and ratings that are given by other users.
There users will be asked to give a review and rating if they did not review this book previously.
Else, they will be displayed a error message showing that they had already reviewed this book.

In this project, I will be handling the book page display part.

### My approach:

1. From the search module, we will be getting a isbn number of the book as the input.
2. So in the part 3 of the project, The details of the book and the reviews will be passed to the html page.
3. If book details are provided, I will be displaying the isbn,title,author and the year of publish in a tabular form.
4. Then, a 5 star rating is asked to the user if the user did not give any rating for that book previously.
5. The user must also give a review as comment for the book. 
6. Later, if the reviews were passed to the html page, those will be displayed else "No reviews were given before" will be displayed.

### Technologies used:
html,css,bootstrap and Jinja2

### Contents of my page:
1. It has a navigation bar to navigate to different pages 
2. It shows the book details in the form of a table which displays isbn,title,author and year of  publish
3. It asks user for a rating along with review in a input box if not given previously.
4. Displays the 
*     Email id of the user who gave the rating and review
*     Star rating given by the user 
*     Review of the book given by the user
These reviews will printed in an order of time sorted based on the time stamp taken

### Testing
unit testing
