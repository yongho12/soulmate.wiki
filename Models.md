# Users

| key              | value    | Misc           |
| ---------------- |:--------:| --------------:|
| id               | int      | NOT NULL       |
| name             | char(50) | NOT NULL       |
| email            | char(50) | NOT NULL Unique|
| city             | char(20) | NOT NULL       |
| state            | char(20) | NOT NULL       |
| hashed_password  | char(100)| NOT NULL       |
| avatar_img  | char(100)| NOT NULL       |
| hashed_password  | char(100)| NOT NULL       |
| hashed_password  | char(100)| NOT NULL       |

# UserProfiles

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |
| group_of      | int      | NOT NULL     |
| start_datetime| date     | NOT NULL     |

# Reviews

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| restaurant_id | int      | NOT NULL, FK |
| content       | text     | NOT NULL     |
| rating        | int      | NOT NULL     |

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