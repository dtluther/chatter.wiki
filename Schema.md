`users`
---

| Field Name | Data Type | Details | 
| --- |:---:| --- |
| id | integer | primary key, not null |
| handle | string | not null, indexed |
| password digest | string | not null |
| first name | string | not null, indexed |
| last name | string | |
| session token | string | not null, indexed, unique |
| created at | datetime | not null |
| updated at | datetime | not null |


`sounds`
---
Field Name | Type | Details
--- | --- | ---
id | integer | primary key, not null
user id | integer | foreign key, not null, indexed
text | string | not null, max length = 240
previous sound id | id | 
created at | datetime | not null
updated at | datetime | not null

`follows (joins table)`
---
Field | Type | Details
--- | --- | ---
id | integer | primary key, not null
follower id | integer | foreign key from users table, not null, indexed
followee id | integer | foreign key from users table, not null, indexed
created at | datetime | not null
updated at | datetime | not null
* `follower` and `followee` come from the `users` table

`likes (joins table)`
---
Field | Type | Details
--- | --- | ---
id | integer | primary key, not null
sound id | integer | foreign key, not null, indexed
user id | integer | not null, indexed
created at | datetime | not null
updated at | datetime | not null