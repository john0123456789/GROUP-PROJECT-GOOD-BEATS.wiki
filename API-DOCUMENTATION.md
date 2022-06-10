# API ROUTES
> **This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.**

# Libraries
>  **A logged in user may create a Library and also delete any of their own Libraries without causing a refresh/redirect.**
* POST /api/library
* DELETE /api/library/:id

# Reviews
> **A Logged in user may create a new review and also edit it by being redirected to a review form. And be able to delete a review without causing a refresh/redirect.**
* GET /api/reviews/new
* GET /api/albums/:id/reviews/reviewId
* POST /api/albums/:id
* POST /api/albums/:id/reviews/reviewId
* DELETE /api/reviews/reviewId

