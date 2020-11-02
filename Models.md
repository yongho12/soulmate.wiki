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

| key           | value           | Misc         |
| ------------- |:------------:   | ------------:|
| id            | int             | NOT NULL     |
| questions     |  char(300)      | NOT NULL     |
| category      | int             | NOT NULL     |

category : personality, ideal partners
questions : hobby, characters, preference

# Examples

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| question_id   | int      | NOT NULL     |
| example       | char(300)| NOT NULL     |


# Answers

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user_id       | int      | NOT NULL, FK |
| question_id   | int      | NOT NULL, FK |
| answer        | int      | NOT NULL     |

# Asks

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| requestor     | int      | NOT NULL, FK |
| recipient     | int      | NOT NULL, FK |
| status        | int      | NOT NULL     |

status: pending, accept, reject

# Relations

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user          | int      | NOT NULL, FK |
| bestie        | int      | NOT NULL, FK |
| status        | int      | NOT NULL     |

status: dating, blocked

# Relationhistoriy

| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |
| user          | int      | NOT NULL, FK |
| bestie        | int      | NOT NULL, FK |
| status        | int      | NOT NULL     |
| time          | time     | NOT NULL     |


#Rules 
| key           | value    | Misc         |
| ------------- |:--------:| ------------:|
| id            | int      | NOT NULL     |

Rules is for matching logics

