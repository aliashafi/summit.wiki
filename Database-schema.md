
**`users`**

| column name         | data type| details                        |
|---------------------|----------|--------------------------------|
| id                  | integer  | not null, primary key          |
| username            | string   | not null, index                |
| firstname           | string   | not null, index                |
| lastname            | string   | not null, index                |
| city                | string   |                                |
| state               | string   |                                |
| country             | string   |                                |
| sex                 | string   | not null, includes: ['M', 'F', 'Other'] |
| session_token       | string   | not null, uniqueness: true     |
| password_digest     | string   | not null                       |
| created_at          | datetime | not null                       |
| updated_at          | datetime | not null                       |

* index on `username, unique: true`
* index on `[:firstname, :lastname], unique: true`

**`followers`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| user_id  | integer   | foreign key, not null |
| follower_id | integer   | foreign key, not null |
* index on `[follower_id, athlete_id], unique: true`
* both `follower_id` and `athlete_id` reference `athletes`


**`activities`**

| column name     | data type | details                          |
|-----------------|-----------|----------------------------------|
| id              | integer   | not null, primary key            |
| user_id         | integer   | not null, foreign key            |
| activity_type   | string    | include: ["Ride", "Run", "Swim"] |
| title           | string    | not null                         |
| distance        | integer   | not null, default: 0             |
| description     | string    |                                  |
| elapsed_time    | integer   | not null, default: 0             |
| elevation_gain  | integer   | not null, default: 0             |
| start_date      | integer   | not null                         |
| end_date        | integer   | not null                         |
| coordinates     | string    | not null                         |
| personal_record | boolean   | includes: [true, false]          |

* `athlete_id` references a given athlete
* all stats default to 0
* `description` does not need to be present
* average_speed will be calculated in the model 
* `elapsed_time` in seconds 


**`routes`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| athlete_id  | integer   | foreign key, not null |
| follower_id | integer   | foreign key, not null |

**`kudos`**

| column name | data type | details                             |
|-------------|-----------|-------------------------------------|
| id          | integer   | primary key, not null               |
| user_id     | integer   | foreign key, not null, indexed true |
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
| user_id     | integer   | foreign key, not null, indexed true |
| activity_id | integer   | foreign key, not null, indexed true |
| comment     | string    | not null                            |

* Kudos are "likes"
* An athlete can comment on activity
* `athlete_id` references `athlete`
* `activity_id` references `activity` 

#### Overview 
A user will have a `profile` with listed `stats` calculated from all activities, recent `activities` and `followers`. A user can post an `activity` of type "Run", "Swim" or "Bike". Any user can `comment` or give `kudos`. 