### Project

    Book Reviews

### Description

    An authenticated user can perform operations like reviewing a book and reading reviews of a book by searching the book either by it's isbn or title or author or published year.

### Web Pages

    * Sign Up 
    * Login 
    * Profile 
    * Search 
    * Book 
    * Reviews 

### Technologies
    
    Python, Flask, SQLAlchemy, HTML, CSS, Bootstrap

### Database Design
    
    There are mainly three tables names as users, book and reviews.
    
    users table consists of six columns name, email, password, date of birth, gender and timestamp in which user eemail is primary key and all other columns satisfies not null constraint.

    books table consists of four columns isbn, title, author and yaer in which book isbn is primary key and all other columns satisfies not null constraint.

    reviews table consists of five columns isbn, email, comments, rating and timestamp in which isbn and email acts as a primary key as well as isbn in reviews table referneces to isbn in books table and email in revies table references to email is users table and all other columns satisfies not null constraint.

   