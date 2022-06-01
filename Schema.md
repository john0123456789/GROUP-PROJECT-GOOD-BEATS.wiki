# DB DIAGRAM

![image](https://user-images.githubusercontent.com/8033523/171511029-a503b357-bf16-4a86-9322-eb41f97a2755.png)

# Users Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null, unique      |
| email       | string    | not null, unique      |
| password    | string    | not null              |

# Libraries Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| userId      | integer   | not null, foreign key |

* userId references Users Table

# Albums Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| trackLists  | text      | not null              |
| genre       | string    | not null              |
| albumCover  | image     | not null              |
| artist      | string    | not null              |
| releaseDate | datetime  | not null              |

# Reviews Table 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| content     | text      | not null              |
| rating      | integer   | not null              |
| userId      | integer   | not null, foreign key |
| albumId     | integer   | not null, foreign key |

* userId references Users Table
* albumId references Albums Table

# AlbumLibraries Table

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| libraryId   | integer   | not null, foreign key |
| albumId     | integer   | not null, foreign key |

* librayId references Libraries Table
* albumId references Albums Table

