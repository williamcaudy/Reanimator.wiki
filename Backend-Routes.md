# Backend Routes
## HTML
* `GET /` `index#root`

## API Endpoints
### `users`
* `POST api/users/signup` -- create a new user
* `POST api/users/signin` -- sign a user in
* `GET api/users/:userId` -- get a particular user's profile
* `GET api/users/:userId/collections/:collectionId` -- get a collection from a particular user
* `POST api/users/:userId/collections` -- create new collection
* `GET api/users/:userId/collections/:collectionId/images` -- get all images from a specific collection
* `GET api/users/:userId/followers` -- get all users following a certain user
* `GET api/users/:userId/following` -- get all users that a certain user is following
* `GET api/users/:userId/following/collections` -- get all collections from a user you are following

### `collections`
* `api/collections` -- get all collections
* `api/collections/:collectionId` -- get a specific collection
* `api/collections/:collectionId/likes` -- get all of a collection's likes
* `api/collections/:collectionId/comments` -- get all of a collection's comments
