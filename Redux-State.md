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
      1: {
         id: 1,
         artistName: "Demo Rock",
         imgUrl: "img.url"
      },
      2: {
         id: 2,
         artistName: "Santana",
         imgUrl: "img2.url"
      },
   },
   tours: {
      1: {
         id: 1,
         "name": "Still Kickin' Tour",
         "artistId": 2,
      }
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