## Users
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
| id      | int       | PK, not null   |
| username  | string        | not null, unique     |
|email |string| not null, unique|
|first_name| string | not null|
|last_name| string||
|hashedPassword| string| not null|

## Creatures
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
|id|int|PK, not null|
|user_id |int|not null|
|image|string|not null|
|name |string|not null|
|category|string|not null|
|origin|string|not null|
|description|string|not null|

* `user_id` references `Users` table
* `category` references `Categories` table

## Lore
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
|id|int|PK, not null|
|user_id|int|not null|
|creature_id|int|not null|
|title|string||
|story|string|not null|

* `user_id` references `Users` table
* `creature_id` references `Creatures` table

## Categories
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
|id|int|PK, not null|
|name |string|not null|

## Saved Creatures
| Column name |  Data Type  |   Details     |
| :---:       |    :----:   |         :---: |
|id|int|PK, not null|
|user_id|int|not null|
|creature_id|int|not null|

* `user_id` references `Users` table
* `creature_id` references `Creatures` table