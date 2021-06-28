
    entities: {
        users: {
            25: {
                id: 25,
                email: JohnSmith@gmail.com,
                username: jsmith1
            },
            66: {
                id: 66,
                email: KateSmith@gmail.com,
                username: ksmith2
            },
            75: {
                id: 75,
                email: MarySmith@gmail.com,
                username: msmith3
            }
        },

        profile: {
            1: {
                user_id: 25,
                starRating: 4.5,
                intro: ''
            },
            2: {
                user_id: 66,
                starRating: 5.0,
                intro: ''
            },
            3: {
                user_id: 75,
                starRating: 4.2,
                intro: ''
            }
        },

        stays: {
            4: {
                user_id: 25,
                price: $150,
                location: 'Los Angeles, CA'
            },
            5: {
                user_id: 66,
                price: $100,
                location: 'New York, NY'
            },
            6: {
                user_id: 75,
                price: $75,
                location: 'Austin, TX'
            }
        },

        reservations: {
            100: {
                user_id: 25,
                time_booked: Jun 28 2011 01:00:11,
                startDate: 05-17-2015,
                endDate 05-18-2015
            },
            101: {
                user_id: 66,
                time_booked: June 29 2011 04:05:23,
                startDate: 06-01-2017,
                endDate: 06-03-2017
            },
            102: {
                user_id: 75,
                time_booked: July 2 2020 07:43:07,
                startDate: 07-17-2018,
                endDate: 07-19-2018
            }
        },

        ratings: {
            20: {
                user_id: 25,
                stay_id: 4,
            },
            21: {
                user_id: 66,
                stay_id: 5, 
            },
            22: {
                user_id: 75,
                stay_id: 6
            }
        }
    }

    session: {
        currentUserId: 25,
    },

    errors: {
        login: ['Invalid Username/Password']
    }
