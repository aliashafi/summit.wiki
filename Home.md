## Database Schema

**`Users`**

| id                  | integer  | not null, primary key          |
|---------------------|----------|--------------------------------|
| username            | string   | not null, index                |
| firstname           | string   | not null, index                |
| lastname            | string   | not null, index                |
| city                | string   |                                |
| state               | string   |                                |
| country             | string   |                                |
| sex                 | string   | not null, includes: ['M', 'F'] |
| friend              | string   |                                |
| follower            | string   |                                |
| mutual_friend_count | integer  |                                |
| session_token       | string   | not null, uniqueness: true     |
| password_digest     | string   | not null                       |
| created_at          | datetime | not null                       |
| updated_at          | datetime | not null                       |