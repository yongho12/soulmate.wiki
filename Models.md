# Users

| key              | value    | Misc           |
| ---------------- |:--------:| --------------:|
| id               | int      | NOT NULL       |
| name             | char(50) | NOT NULL       |
| email            | char(50) | NOT NULL Unique|
| city             | char(20) | NULL           |
| state            | char(20) | NULL           |
| hashed_password  | char(100)| NOT NULL       |
| avatar           | char(100)| NOT NULL       |
| photo            | char(100)| NOT NULL       |
| status           | char(10) | NOT NULL       |

status : searching, dating, reported 

# Questions

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| questions     |  char(300)      | NOT NULL |
| category  | int      | NOT NULL |

category : personality, ideal partners
questions : hobby, characters, preference

# Useranswers

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| question_id   | int      | NOT NULL, FK |
| answer        | int      | NOT NULL     |

# Favorites

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |

# Restaurants

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| name          | char(50) | NOT NULL     |
| address       | char(200)| NOT NULL     |
| city          | char(20) | NOT NULL     |
| state         | char(20) | NOT NULL     |
| avg_rating    | float(1) | NOT NULL     |
| min_price     | int      | NOT NULL     |
| max_price     | int      | NOT NULL     |