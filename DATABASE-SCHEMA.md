
![instagram](https://user-images.githubusercontent.com/99513086/180281136-305c13e2-38e4-4109-a884-879f897be5de.png)

----------------------------------------------------------------------------------------------------------------------------------------------

## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      | 
| followers      | integer   | not null              | 
| following      | integer   | not null              | 
| bio            | varchar   | not null              | 
| hashedPassword | varchar   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 


## Posts
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| caption        | varchar   | not null              | 
| likeId         | integer   | not null              |
| imageId        | integer   | not null              |
| userId         | integer   | not null, foreign key | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Followers
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| totalFollowers | integer   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Followings
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| totalFollowing | integer   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Likes
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| postId         | integer   | not null              | 
| userId         | integer   | not null              |
| totalLikes     | integer   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Images
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| image          | varchar   | not null              | 
| userId         | integer   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Comments
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, foreign key | 
| postId         | integer   | not null, foreign key | 
| content        | varchar   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |