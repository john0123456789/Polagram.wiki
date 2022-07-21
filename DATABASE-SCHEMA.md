
![instagram](https://user-images.githubusercontent.com/99513086/180301609-dcf5d7a0-3b33-4570-b429-44decf7c77a6.png)

----------------------------------------------------------------------------------------------------------------------------------------------

## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      |  
| bio            | varchar   | not null              | 
| hashedPassword | varchar   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 


## Posts
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| caption        | varchar   | not null              | 
| likeId         | integer   | not null, foreign key |
| imageURL       | varchar   | not null              |
| userId         | integer   | not null, foreign key | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Followers
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| followerId     | integer   | not null, foreign key |
| followingId    | integer   | not null, foreign key |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Likes
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| postId         | integer   | not null, foreign key | 
| userId         | integer   | not null, foreign key |
| totalLikes     | integer   | not null              |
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