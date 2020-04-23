# <h1>Search:</h1>
<p> The implementation of searching is as follows:<br>
<h3>Home page:</h3>
*  Search based on the text in the search box and radio button option.<br>
*  Select the year and author from the drop-down list is optional.<br>
*  Enter submit to begin the search. Then it redirects to search page.<br>
*  Display the list of books with hyperlinks. On clicking the required link user can navigate to the Book page.<br><p>
<br>
#<h1>Book-page</h1>
<p>Whenever the users click on a book from the results of the search page,through the book-route the page will be redirects to the book page.The required book will be fetch from the book list which are stored in the database based on ISBN number.By this ISBN number the book and its details are displayed on the html page </p>
<br>
<h1> Reviewer page<h1>
<p>
1. Here through the reviewer route the page reviewer.html will be displayed.<br>
2. Here we send a query as login Id into the database of review details(login Id, review, rating) so from its not matches with that user will rate the book and can comment.<br>
3. If not an error message will be thrown.
4. There we will provide a submit button by clicking on that to can find out his comment on the book page.
