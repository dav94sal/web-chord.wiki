# Example Redux State

```javascript
{
   session: {
      user: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io",
         firstName: "Demo",
         lastName: "User",
         isArtist: "true",
         artistName: "Demo Rock"
      }
   },
   artists: {
      all: {
         1: {
            id: 1,
            artistName: "Demo Rock"
         },
         2: {
            id: 2,
            title: "Groceries",
            description: "Things I've eaten and need more of",
            todo_item_ids: [5, 6, 7, 8]
         }
      },
      current: {
         id: 2,
         title: "Groceries",
         description: "Things I've eaten and need more of",
         todo_item_ids: [5, 6, 7, 8]
      }
   },
   tour: {
      id: 1,
      title: "Kitchen counters",
      description: "disinfect and rinse",
      complete: false,
      todolist_id: 1
   },
   merch: {
      1: {
         id: 1,
         name: 'Demo'
      },
      2: {
         id: 2,
         name: 'Demo'
      },
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
      ]
}
```