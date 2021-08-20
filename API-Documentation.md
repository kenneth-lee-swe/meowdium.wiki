# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Catnips
* A logged in user can catnip(like) with visible confirmation causing a refresh/redirect. 
  * `POST /api/pawsts/:id/catnips` - like a pawst
  * `DELETE /api/catnips/:id` - like a pawst