# Database Schema

![Schema](https://github.com/Ace-0101/MovieTracker/blob/main/dbmovieapp.png)


## Users
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| username | string | Not Null, varchar 40 |
| email | string | Not Null, Unique, varchar 255|
| hashed_password | string.binary | Not Null |

### Model Associations:
* Unique index on `[email]`
* Users `one-to-many` `Favorites` association.
* Users `one-to-many` `Reviews` association.

***
## Movies
| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| movie_name| varchar 100 |  Not Null, unique |
| actors | varchar | Not Null |
| movie_date | varchar | Not Null|
| movie_info | varchar | Not Null |
| movie_url | varchar | Not Null |

### Model Associations:
* Unique index on `[movie_name]`
* Movies `one-to-many` `category` association.
* Movies `one-to-many` `Reviews` association.
