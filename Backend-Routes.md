# Backend Routes
## HTML
* `GET /` `index#root`

## API Endpoints
### `users`
* `POST api/users/signup` -- create a new user
* `POST api/users/signin` -- sign a user in
* `GET api/users/:userId` -- get a particular user's profile
* `GET api/users/:userId/collections/:collectionId` -- get a collection from a particular user

### `collections`
* `GET api/collections` -- get all collections
* `GET api/collections/:collectionId` -- get a specific collection
* `POST api/collections` -- create a new collection
* `DELETE api/collections/:collectionId` -- delete a collection and all its images
* `GET api/collections/:collectionId/likes` -- get all of a collection's likes
* `GET api/collections/:collectionId/comments` -- get all of a collection's comments
* `GET api/following/:friendId/collections` -- get all collections from a user you are following

### `images`
* `GET api/collections/:collectionId/images` -- get all images from a specific collection
* `POST api/collections/:collectionId/images` -- add image to a specific collection
* `GET api/collections/:collectionId/images/:imageId` -- get an image from a collection
* `DELETE api/collections/:collectionId/images/:imageId` -- remove an image from a collection

### `friendships`
* `GET api/followers` -- get all users follow you
* `GET api/following` -- get all users you are following

