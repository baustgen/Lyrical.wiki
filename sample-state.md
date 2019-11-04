```javascript {
  entities: {
    users: {
      11: {
        id: 11,
        username: "chanceb3",
      },
      25: {
        id: 25,
        username: "MitchellQBrown",
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Cocoa Butter Kisses",
        artistId: 1,
        album: "Acid Rap",
        lyrics: "Na-na-na-na-na-na-na-na-na-na, igh
                 Na-na-na-na-na-na-na-na-na-na, igh
                 Cigarettes on cigarettes, my mama think I stank
                 I got burn holes in my hoodies, all my homies think it's dank
                 I miss my cocoa butter kisses
                 I miss my cocoa butter kisses
                 Cigarettes on cigarettes, my mama think I stank
                 I got burn holes in my hoodies, all my homies think it's dank
                 I miss my cocoa butter kisses (Kisses, kisses)
                 I miss my cocoa butter kisses...",
        annotations: [10, 11],
        comments: [1, 2, 3]
      },
      2: {
        id: 2,
        title: "Tough",
        artistId: 3,
        album: "From Michigan With Love",
        lyrics: "Maybe it's 'cause your mom never kissed you
                 If you ever cried, you'd wipe with muscle tissue
                 You bench pressing more than me's not the issue
                 I know you're actually weaker than that
                 Let's open up and get deeper than that
                 Like why, why are you only vulnerable when no-one's around?
                 Your gym membership is not a crown..."
        annotations: [12],
        comments: []
      },
      3: {
        id: 3,
        title: "Bud Like You",
        artistId: 2,
        album: "The Click",
        lyrics: "Way up, way up
                 Way up to the sky
                 When everybody here is sneaking in and getting high
                 Way up, way up
                 Way up to the moon
                 Boy it's good to know I got a bud like you
                 Enough, enough
                 There's no celebrities here
                 So why's the bouncer taking everything so seriously?
                 It's you and I
                 It's cool you feel the same
                 Like why's the DJ here?
                 If he's just pressing play..."
        annotations: [],
        comments: []
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Chance the Rapper"
      },
      2: {
        id: 2,
        name: "AJR"
      },
      3: {
        id: 3,
        name: "Quinn XCII"
      }
    }
    annotations: {
      10: {
        id: 10
        body: "Chance is experiencing nostalgia while...",
        startIndex: 47,
        endIndex: 93,
        userId: 25,
        trackId: 1,
        upvotes: 0
      },
      11: {
        id: 11
        body: "Chance’s grandmother is a devoted Christian...",
        startIndex: 136,
        endIndex: 168,
        userId: 11,
        trackId: 1,
        upvotes: 2
      },
      12: {
        id: 12
        body: "Conventionally, a tissue is meant to...",
        startIndex: 26,
        endIndex: 49,
        userId: 11,
        trackId: 2,
        upvotes: 1
      }
    },
    comments: {
      1: {
        id: 1
        body: "Love this song!!!",
        annotationId: null,
        userId: 25,
        trackId: 1
      },
      2: {
        id: 2
        body: "Don't think I agree with you...",
        annotationId: 11,
        userId: 25,
        trackId: 1
      },
      3: {
        id: 3
        body: "My mom loved cocoa-butter",
        annotationId: 1,
        userId: 11,
        trackId: 1
      }
    },
    upvotes: {
      23: {
        id: 23
        userId: 25,
        annotationId: 11
      },
      31: {
        id: 31
        userId: 11,
        annotationId: 11
      },
      34: {
        id: 34
        userId: 25,
        annotationId: 12
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}```