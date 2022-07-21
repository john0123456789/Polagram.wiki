
![instagram](https://user-images.githubusercontent.com/99513086/180252103-203be9ca-dae8-40cf-a178-b7e48aedaa5d.png)


----------------------------------------------------------------------------------------------------------------------------------------------

## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      | 
| postCount      | integer   | not null              | 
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
| image          | varchar   | not null              | 
| caption        | varchar   | not null              | 
| likes          | integer   | not null              |
| commentCount   | integer   | not null              |
| userId         | integer   | not null, foreign key | 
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