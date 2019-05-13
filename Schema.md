## `users`
| name        | data type | details         |
|-------------|-----------|-----------------|
| `name`      | String    | required: true  |
| `email`     | String    | required: true  |
| `password`  | String    | required: true  |
| `avatarUrl` | String    | required: false |

## `collections`
| name                    | data type | details                        |
|-------------------------|-----------|--------------------------------|
| `ownerId`               | Number    | required: true                 |
| `title`                 | String    | required: false                |
| `notificationFrequency` | Number    | required: false                |
| `animationSpeed`        | Number    | required: true, default: 0.1   |
| `completed`             | Boolean   | required: true, default: false |
| `hidden`                | Boolean   | required: true, default: false |

## `images`
| name           | data type | details        |
|----------------|-----------|----------------|
| `collectionId` | Number    | required: true |
| `imgName`      | String    | required: true |
| `imgData`      | Number    | required: true |

## `friendships`
| name         | data type | details        |
|--------------|-----------|----------------|
| `followerId` | Number    | required: true |
| `followeeId` | Number    | required: true |

## `comments`
| name           | data type | details        |
|----------------|-----------|----------------|
| `authorId`     | Number    | required: true |
| `collectionId` | Number    | required: true |
| `body`         | String    | required: true |

## `likes`
| name           | data type | details        |
|----------------|-----------|----------------|
| `collectionId` | Number    | required: true |
| `userId`       | Number    | required: true |



