Database Schema for the Catalyst project.

## Schema snapshot

![](https://res.cloudinary.com/lpriya/image/upload/v1633857269/Catalyst/Catalyst_Database_schema_qxvumr.png)

## Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | int       | not null, primary key |
| name           | varchar   | not null              |
| email          | varchar   | not null, unique      |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Stories
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| authorId    | int       | not null, foreign key |
| title       | varchar   | not null              |
| subtitle    | varchar   |                       |
| imageUrl    | varchar   |                       |
| body        | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* `authorId` references `Users` table


## Comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| storyId     | int       | not null, foreign key |
| body        | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* `userId` references `Users` table
* `storyId` references `Stories` table

## Likes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| storyId     | int       | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* `userId` references `Users` table
* `storyId` references `Stories` table

## Follows
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| userId      | int       | not null, foreign key |
| followerId  | int       | not null, foreign key |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

* `userId` references `Users` table
* `followerId` references `Users` table