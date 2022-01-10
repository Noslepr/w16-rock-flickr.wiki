# users
| column         | datatype    | details  |
|----------------|-------------|----------|
| id             | int         | PK       |
| userName       | varchar(50) | NOT NULL |
| email          | varchar(100)| NOT NULL |
| hashedPassword | varchar     | NOT NULL |
| createdAt      | timestamp   | NOT NULL |
| updatedAt      | timestamp   | NOT NULL |

# photos
| column         | datatype    | details                  |
|----------------|-------------|--------------------------|
| id             | int         | NOT NULL                 |
| userId         | int         | NOT NULL FK -> Users(id) |
| albumId        | int         | FK -> Albums(id)         |
| photoUrl       | varchar     | NOT NULL                 |
| description    | text        |                          |
| createdAt      | timestamp   | NOT NULL                 |
| updatedAt      | timestamp   | NOT NULL                 |

# comments
| column         | datatype    | details                  |
|----------------|-------------|--------------------------|
| id             | int         | NOT NULL                 |
| userId         | int         | NOT NULL FK -> Users(id) |
| photoId        | int         | NOT NULL FK -> Photos(id)|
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



