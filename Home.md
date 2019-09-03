## Database Schema

**`Athletes`**
| id                  | integer  | not null, primary key          |
|---------------------|----------|--------------------------------|
| username            | string   | not null, index                |
| firstname           | string   | not null, index                |
| lastname            | string   | not null, index                |
| city                | string   |                                |
| state               | string   |                                |
| country             | string   |                                |
| sex                 | string   | not null, includes: ['M', 'F'] |
| mutual_friend_count | integer  |                                |
| session_token       | string   | not null, uniqueness: true     |
| password_digest     | string   | not null                       |
| created_at          | datetime | not null                       |
| updated_at          | datetime | not null                       |


**`Stats`**
| id                           | integer | not null, primary key |
|------------------------------|---------|-----------------------|
| athlete_id                   | integer | not null, foreign key |
| biggest_ride_distance        | integer | not null, default: 0  |
| biggest_climb_elevation_gain | integer | not null, default: 0  |


** `Activity Stats` **
| id                | integer | not null, primary key                                                      |
|-------------------|---------|----------------------------------------------------------------------------|
| athlete_id        | integer | not null, foreign key                                                      |
| activity_type     | string  | includes: ["recent_ride_totals", "recent_run_totals", "recent_swim_totals"]|
| count             | integer | not null, default: 0                                                       |
| distance          | integer | not null, default: 0                                                       |
| moving_time       | integer | not null, default: 0                                                       |
| elapsed_time      | integer | not null, default: 0                                                       |
| elevation_gain    | integer | not null, default: 0                                                       |
| achievement_count | integer | not null, default: 0                                                       |

