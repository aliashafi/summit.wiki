``` js

{
  entities: {
    users: {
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
        userId: 1,
        followerId: 2, 
        personal_record: 8509,
      },
      2: {
        userId: 2,
        followerId: 3,
        personalRecord: 8509    
      },
    },

    activities: {
      1: {
            userId: 1,
            activityType: 'Run',
            title: "fastest run ever!",
            description: "feelin good today",
            distance: 9,
            elapsedTime: 5400,
            elevationGain: 954,
            startDate: "2019-09-01T15:48:38Z"
            endDate: "2019-09-01T16:54:13Z",
            coordinates: `stringified json object`
            personalRecord: 'false'
        },
        2: {
            userId: 1,
            activityType: 'Ride',
            title: "slowest ride ever!",
            description: "feelin bad today",
            distance: 54,
            elapsedTime: 54000,
            elevationGain: 3000,
            startDate: "2019-09-01T15:48:38Z"
            endDate: "2019-09-01T16:54:13Z",
            coordinates: `coordinates in string`
            personalRecord: 'false'
        },
    routes: {
        1: {
            coordinates: 'string',
        },
        2: {
           coordinates: 'string',
        },

    kudos: {
        1: {
            userId: 1,
            activityId: 3
        },
        2: {
            userId: 1,
            activityId: 3
        }
    }
    comments: {
        1: {
            userId: 1
            activityId: 3
            comment: "you are a superstar!!"
        }
        2: {
            userId: 2
            activityId: 1
            comment: "you are the best!!"
        }
    }


  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentuserId: 25 }
}

```