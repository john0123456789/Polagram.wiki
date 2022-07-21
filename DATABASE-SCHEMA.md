
![instagram](https://user-images.githubusercontent.com/99513086/180280978-9fcbbafb-ba4e-4ec4-8515-8c340a4e6157.png)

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