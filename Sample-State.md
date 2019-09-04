``` js

{
  entities: {
    athletes: {
      1: {
        id: 1,
        username: "aliashafi",
        firstname: "Alia",
        lastname: "Shafi",
        city: "San Francisco",
        state: "CA",
        country: "USA",
        sex: "F"
      },
      2: {
        id: 2,
        username: "anandwa",
        firstname: "Anand",
        lastname: "Rajesh",
        city: "Seattle",
        state: "WA",
        country: "USA",
        sex: "M"
      },
      3: {
        id: 3,
        username: "HardcoreHasBeen",
        firstname: "Peter",
        lastname: "Wooley",
        city: "San Francisco",
        state: "CA",
        country: "USA",
        sex: "M"
      },
    },
    followers: {
      1: {
        athlete_id: 1,
        follower_id: 2, 
        personal_record: 8509,
      },
      2: {
        athlete_id: 2,
        follower_id: 3,
        personal_record: 8509    
      },
    },

    activities: {
      1: {
        athlete_id: 1,
        activity_type: 'Run',
        title: "fastest run ever!",
        description: "feelin good today",
        distance: 9,
        elapsed_time: 5400,
        elevation_gain: 954,
        start_date: "2019-09-01T15:48:38Z"
        end_date: "2019-09-01T16:54:13Z",
        coordinates: `stringified json object`
          personal_record: 'false'
        },
        2: {
            athlete_id: 1,
            activity_type: 'Ride',
            title: "slowest ride ever!",
            description: "feelin bad today",
            distance: 54,
            elapsed_time: 54000,
            elevation_gain: 3000,
            start_date: "2019-09-01T15:48:38Z"
            end_date: "2019-09-01T16:54:13Z",
            coordinates: `stringified json object`
            personal_record: 'false'
        },
    },
    segment_records: {
        1: {
            athlete_id: 1
            segment_id: 2
        },
        2: {
            athlete_id: 1
            segment_id: 3
        }
    },
    segments: {
        1: {
            coordinates: `stringified json object`,
            title: 'kick ur butt hill'
        },
        2: {
            coordinates: `stringified json object`,
            title: 'hawk hill'
        },
    }
    kudos: {
        1: {
            athlete_id: 1,
            activity_id: 3
        },
        2: {
            athlete_id: 1,
            activity_id: 3
        }
    }
    comments: {
        1: {
            athlete_id: 1
            activity_id: 3
            comment: "you are a superstar!!"
        }
        2: {
            athlete_id: 2
            activity_id: 1
            comment: "you are the best!!"
        }
    }


  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}

```