Example of potential state for Redux:
```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "3JSmith",
        first_name: "John Jacob Jingleheimer",
        last_name: "Smith",
        followee_ids: [2, 3]
      }.
      2: {
        id: 2,
        username: "seconduser",
        first_name: "bob",
        last_name: "johnson",
        followee_ids: [1]
      },
      3: {
        id: 3,
        username: "notakaren",
        first_name: "Becky",
        last_name: "",
        followee_ids: [2],
      }
    },
    sounds: {
      1: {
        id: 1,
        text: 'OMG my first trivial sound!!!',
        author_id: 1,
        users_who_like: [2, 3],
        previous_sound_id: null
      },
      2: {
        id: 2,
        text: 'Wish I could have been first',
        author_id: 2,
        users_who_like: [3],
        previous_sound_id: 1
      },
      3: {
        id: 3,
        text: "Would y'all stop making noise",
        author_id: 3,
        users_who_like: [],
        previous_sound_id: 2
      }
    }
  }
}