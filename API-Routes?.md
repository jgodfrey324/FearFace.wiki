# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


### Comments
A logged in user may post or delete one of their own comments, adding/removing it from the list of visible comments without causing a redirect.

`POST /api/posts/:id/comments`
`DELETE /api/comments/:id`

A logged in user may view comments made on a post.

`GET /api/posts/:id/comments`


### Friends
A logged in user can 'friend' or 'unfriend' a user without causing a redirect.

`POST /api/users/:id/friends`
`DELETE /api/friends/:id`

A logged in user may view a list of the users they follow.

`GET /api/user/:id/friends`


### Products
A logged in user may post/update or delete a product without causing a redirect.

`POST /api/users/:id/products`
`PUT /api/products/:id`
`DELETE /api/products/:id`

A logged in user may view all products.

`GET /api/products`

A logged in user may view all their posted products.

`GET /api/user/:id/products`


### Posts
A logged in user may post/update or delete a post without causing a redirect.

`POST /api/users/:id/posts`
`PUT /api/posts/:id`
`DELETE /api/posts/:id`

A logged in user may view all posts.

`GET /api/posts`

A logged in user may view a posts full content.

`GET /api/posts/:id`

A logged in user may view their posts.

`GET /api/user/:id/posts`