# users
|                |             |          |
|----------------|-------------|----------|
| id             | int         | PK       |
| userName       | varchar(50) | NOT NULL |
| email          | varchar(100)| NOT NULL |
| hashedPassword | varchar     | NOT NULL |
| createdAt      | timestamp   | NOT NULL |
| updatedAt      | timestamp   | NOT NULL |

# images
|                |             |          |
|----------------|-------------|----------|
| id             | int         | NOT NULL |
| userId         | int         | NOT NULL |
| albumId        | int         | NOT NULL |
| imageUrl       | varchar(256)| NOT NULL |
| content        | varchar(256)|
| createdAt      | timestamp   | NOT NULL |
| updatedAt      | timestamp   | NOT NULL |