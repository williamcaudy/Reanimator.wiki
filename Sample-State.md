```
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "name": "Guest User",
        "email": "guest@reanimator.com",
        "avatarUrl": "./avatars/default_icon.png"
      },
      "6": {
        "id": 6,
        "name": "Thomas A. Anderson",
        "email": "neo@the-matrix.io",
        "avatarUrl": "./avatars/default_icon.png"
      }
    },
    "collections": {
      "1": {
        "id": 1,
        "ownerId": 1,
        "title": "Growing tree",
        "completed": true,
        "hidden": false,
        "notificationFrequency": 3600,
        "animationSpeed": 0.2
      },
      "5": {
        "id": 5,
        "ownerId": 6,
        "title": "Building a house",
        "completed": false,
        "hidden": false,
        "notificationFrequency": 86400,
        "animationSpeed": 0.1
      }
    },
    "images": {
      "1203": {
        "id": 1203,
        "collectionId": 5,
        "fileName": "house1203.jpg",
        "fileData": "PHOTO DATA HERE"
      },
      "1854": {
        "id": 1854,
        "collectionId": 1,
        "fileName": "oak1854.jpg",
        "fileData": "PHOTO DATA HERE"
      }
    },
    "comments": {
      "100": {
        "id": 100,
        "authorId": 6,
        "collectionId": 5,
        "body": "Whoa."
      },
      "259": {
        "id": 259,
        "authorId": 13,
        "collectionId": 1,
        "body": "Nice tree!"
      }
    },
    "likes": {
      "39": {
        "id": 39,
        "collectionId": 5,
        "userId": 6
      },
      "100": {
        "id": 100,
        "collectionId": 5,
        "userId": 6
      }
    },
    "friendships": {
      "1": {
        "id": 1,
        "followerId": 1,
        "followeeId": 6
      }
    },
    "session": {
      "currentUser": {
        "id": 1
      }
    },
    "errors": {
      "login": [
        "User name does not exist",
        "Invalid password"
      ],
      "signup": [
        "Password does not meet minimum requirements",
        "User name is already taken"
      ],
      "photoUpload": [
        "File is not a valid format",
        "File size is too large"
      ]
    }
  }
}
