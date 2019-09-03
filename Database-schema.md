### Database Schema

**`athletes`**

| column name         | data type| details                        |
|---------------------|----------|--------------------------------|
| id                  | integer  | not null, primary key          |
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

* index on `username, unique: true`
* index on `[:firstname, :lastname]`

**`followers`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| athlete_id  | integer   | foreign key, not null |
| follower_id | integer   | foreign key, not null |
* index on `[follower_id, athlete_id], unique: true`
* both `follower_id` and `athlete_id` reference `athletes`

**`stats`**

| column name                  |data type| details               |
|------------------------------|---------|-----------------------|
| id                           | integer | not null, primary key |
| athlete_id                   | integer | not null, foreign key |
| biggest_ride_distance        | integer | not null, default: 0  |
| biggest_climb_elevation_gain | integer | not null, default: 0  |

* index on `[:athlete_id]`


**`activities`**

| column name     | data type | details                          |
|-----------------|-----------|----------------------------------|
| id              | integer   | not null, primary key            |
| athlete_id      | integer   | not null, foreign key            |
| activity_type   | string    | include: ["Ride", "Run", "Swim"] |
| title           | string    | not null                         |
| distance        | integer   | not null, default: 0             |
| description     | string    |                                  |
| moving_time     | integer   | not null, default: 0             |
| elapsed_time    | integer   | not null, default: 0             |
| elevation_gain  | integer   | not null, default: 0             |
| start_date      | integer   | not null                         |
| end_date        | integer   | not null                         |
| timezone        | integer   | not null                         |
| coordinates     | array     | not null                         |
| average_speed   | integer   | not null                         |
| max_speed       | integer   | not null                         |
| personal_record | boolean   | includes: [true, false]          |

* `athlete_id` references a given athlete
* `coordinates` will be imported from gpx file to render map
* all stats default to 0
* `description` does not need to be present

**`segment_records`**

| column name     | data type | details                             |
|-----------------|-----------|-------------------------------------|
| id              | integer   | primary key, not null               |
| althete_id      | integer   | foreign key, not null, indexed true |
| segment_id      | integer   | foreign key, not null, indexed true |
| personal_record | integer   | not null                            |

* `athlete_id` references `athlete` 
* `segment_id` references `segment`  

**`segments`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| coordinates | array     | not null              |
| title       | string    | not null              |

**`kudos`**

| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | primary key, not null               |
| althete_id  | integer   | foreign key, not null, indexed true |
| activity_id | integer   | foreign key, not null, indexed true |

* Kudos are "likes"
* An athlete can like an `activity`
* `athlete_id` references `athlete`
* `activity_id` references `activity`
* index on `[:athlete_id, :activity_id], unique: true`


**`comments`**

| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | primary key, not null               |
| althete_id  | integer   | foreign key, not null, indexed true |
| activity_id | integer   | foreign key, not null, indexed true |
| comment     | string    | not null                            |

* Kudos are "likes"
* An athlete can comment on activity
* `athlete_id` references `athlete`
* `activity_id` references `activity` 

#### Overview 
An athlete will have a `profile` with listed `stats`, recent `activities` and `followers`. A user can post an `activity` of type "Run", "Swim" or "Bike". Any user can `comment` or give `kudos`. 