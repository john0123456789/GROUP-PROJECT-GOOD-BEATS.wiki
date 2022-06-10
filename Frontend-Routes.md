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
This page displays ten most random albums, as well as a navigation bar with login/signup or logout buttons. Each album will have a picture that acts as a link that takes you to the album page.
* GET /

# /libraries/:id
This page displays all of the albums in the library and will allow us to add/edit/delete libraries.
* GET /libraries/:id
* POST /libraries
* DELETE /libraries/:id
* PUT/PATCH /libraries/:id

# /users/:id
This page displays all of the libraries of the user
* GET /users/:id

# /albums
This page displays all of the albums on the websites collection sorted by release date.
* GET /albums

# /albums/:id
This page displays information such as tracklist/reviews for the specific album. There will be buttons to like the album, add the album to a library, and leave a review/rating.
*GET /albums/:id

# /albums/:id/reviews
This page displays all of the reviews of a specific album.
*GET /reviews
*POST /reviews
*DELETE /reviews/:id
*PUT/PATCH /reviews/:id










