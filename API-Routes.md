# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.
### Comments
* A logged in user may add one of their own Comments, adding it to the list of visible Comments without causing a refresh/redirect
	* ```POST /api/comments/:id```
* A logged in user may delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect.
	* ```DELETE /api/comments/:id```
* A logged in user may edit one of their own comments, changing the visible text of the comment without causing a refresh/redirect
	* ```PUT /api/comments/:id```