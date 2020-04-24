### User Story
    
    Once the user has login then the user will be redirected to search page where user can search for a book in order to make a review or to read the reviews for the searched book.
 
### Search Functionality

    This functionality is designed by V. Pavan Kumar

### Implementation Procedure

     First I have designed the search web page in such a way it consists of form with a search input and a submit button. The method used here is POST. Once user has typed either the book isbn or title or author or published year and clicked on submit buttom then search route will be called and this search route is present in application.py file.

     When the route is for the search then a function named search will be executed. In this search function I will get the the input typed in search page using request.form.get and then I am formating this input with % on both the ends of input. So, no input will be in the form of

           %input% 

     From now this formatted string is called as query

     All the above procedure will be executed only if after user has login otherwise user will be redirected to login page.
     
     The reason I formatted the input is that we need to get the book results even though user has type any serach parameter (i.e isbn, title, author, year) even partially.
     
     Now using sqlalchemy I have written a query such that we can retrieve all books that matches with the input. The query used is
     
     Book.query.filter(or_(Book.isbn.ilike(query), Book.title.ilike(query), Book.author.ilike(query), Book.year.ilike(query))).all()**

     The equivalent SQL statement for the above query is 

     SELECT * FROM Books WHERE isbn ILIKE query OR title ILIKE query OR author ILIKE query OR year ILIKE query

### Book Page UI

     After getting all the books then I am sending it to another vweb page named Book Page where all these books will be displayed in the form of cards. Where each card consists information like book title and a button named review. On clicking review button user will be able to see as well as read the reviews for that book. 
     
    The table on which I perform query is books table.

### Design

     [Search Page](https://docs.google.com/document/d/1YK3B5Y-8vzvNEjObBVQitFwldgCVhf5GS5jOxuVqqc0/edit?usp=sharing)
     [Book Page UI](https://docs.google.com/document/d/18kgQ7KGYTutfBh3FimhG6tNaVs6v-aJgchW_F4AN-TI/edit?usp=sharing)
    
### Routes at Server Side

     @app.route("/search", methods=["GET"])

         This route allows only GET request in which we will check whether user is login or not if so user is able to see search page otherwise user will be redirected to login page.
 
     @app.route("/results", methods=["GET", "POST"])

         This route allows both GET and POST requests.

         In case of POST I am getting user input from search page. storing it in that session and getting the books based on it and displaying them in results page.

         In case of GET I am getting the last search made by user in search page and displaying those books that matches with search criteria on results page. This GET request is generated if and only if user is trying to access results page from a python code either by searching manually.

### Technical Requirements
     
     Python, Flask, SQLAlchemy, HTML, CSS and Bootstrap

### Functional Requirements
    
     First we wll check whether user is login or not if not login user will be redirected to Login page. After login sucessfully after user searhed for a book we will first check if there is any book that matche with search input if so results are displayed otherwise A message saying No Results Found will be displayed on the book page.

### Testing

     * Unit Testing
     * Assert