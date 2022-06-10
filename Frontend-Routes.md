# User-facing Routes
# /login
This page displays a log in form
* GET /users/login
* POST /users/login

# /register
This page displays a signup form.
* GET /users/register
* POST /users/register

# /
This page displays some albums, as well as a navigation bar with login/signup or logout button when signed in. Each album will have a picture that acts as a link that takes you to the album page.
* GET /

# /libraries/:id
This page displays all of the albums in the library of a logged in user and will allow the user to add, edit, and delete their owned libraries.
* GET /libraries
* GET /libraries/:id
* POST /libraries/new
* DELETE /libraries/:id
* PUT /libraries/:id

# /albums
This page displays all of the available albums.
* GET /albums

# /albums/:id
This page displays information such as track list and reviews for the specific album. There will be buttons to leave a review as well as to edit and delete your own review. And buttons to add to library, and to create a library.
* GET /albums/:id

# /albums/:id
This page displays all of the reviews of a specific album with buttons that allows users to create new reviews and edit/delete their own reviews.
* GET /albums/:id
* POST /albums/:id
* DELETE /reviews/:id
* POST /albums/:id/reviews/reviewId










