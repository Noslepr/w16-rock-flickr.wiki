# users
| column         | datatype    | details  |
|----------------|-------------|----------|
| id             | int         | PK       |
| userName       | varchar(50) | NOT NULL |
| email          | varchar(100)| NOT NULL |
| hashedPassword | varchar     | NOT NULL |
| createdAt      | timestamp   | NOT NULL |
| updatedAt      | timestamp   | NOT NULL |

# images
| column         | datatype    | details                  |
|----------------|-------------|--------------------------|
| id             | int         | NOT NULL                 |
| userId         | int         | NOT NULL FK -> Users(id) |
| albumId        | int         | NOT NULL FK -> Albums(id)|
| imageUrl       | varchar(256)| NOT NULL                 |
| content        | varchar(256)|                          |
| createdAt      | timestamp   | NOT NULL                 |
| updatedAt      | timestamp   | NOT NULL                 |

# comments
| column         | datatype    | details                  |
|----------------|-------------|--------------------------|
| id             | int         | NOT NULL                 |
| userId         | int         | NOT NULL FK -> Users(id) |
| imageId        | int         | NOT NULL FK -> Images(id)|
| comment        | text        | NOT NULL                 |
| createdAt      | timestamp   | NOT NULL                 |
| updatedAt      | timestamp   | NOT NULL                 |

# albums
| column         | datatype    | details                  |
|----------------|-------------|--------------------------|
| id             | int         | NOT NULL                 |
| userId         | int         | NOT NULL FK -> Users(id) |
| title          | varchar(256)| NOT NULL                 |
| createdAt      | timestamp   | NOT NULL                 |
| updatedAt      | timestamp   | NOT NULL                 |



