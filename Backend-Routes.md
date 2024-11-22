# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Sessions

### Signup

* A user can signup for an account

  * `POST /api/session`

```python3
{
  username: "Santana",
  password: "password
  firstName: "Carlos",
  lastName: "Santana",
  email: "csan@ms.io,
  isArtist: True,
  artistName: "Santana
}
```

### Login

* A user can login

  * `GET /api/session`

```python3
{
  credential: "Santana",
  password: "password"
}
```

### Logout

* A user can logout

  * `DELETE /api/session`

```python3
{ message: "Successfully logged out" }
```

## Artists

## All Artists

* A user can view a list of all artists
  * `GET /api/artists/`

```python3
{
  artists: [
    { id: 1, artist_name: "Santana", imgUrl: "img.url" }
    { id: 2, artist_name: "Burrell", imgUrl: "img2.url" }
  [
}
```

## Tours

### All Artist Tours

* A logged in artist can view all of their tours

  * `GET /api/tours/`
  * Requires authentication / authorization

```python3
{
  tours: [
    { name: "Still kickin' Tour", artistName: "Santana" }
    { name: "Spring 2025", artistName: "Burrell" }
  [
}
```

### Latest Tour

* A user can view all shows in an artists most recent tour

  * `GET /api/artists/:artistId/latest-tour/`
  * Includes all shows

```python3
{
  tour: {
    name: "Still kickin' Tour",
    artistName: "Santana",
    shows: [
      { 
        date: "Mar 10 2025",
        time: "8pm"
        location: "Houston, Tx",
      },
    [
  }
}
```

### Add Tour

* A logged in artist can create new tours
  
  * `POST /api/tours/` 
  * Requires authentication / authorization
  * Request:

```python3
{
  name: "Demo Tour",
  artistId: 1,
}
```

  * Response:

```python3
{
  tourId: 4
  name: "Demo Tour",
  artistId: 1,
}
```

### Edit Tour by Id

* A logged in artist can edit existing tours
  
  * `POST /api/tours/:tourId` 
  * Requires authentication / authorization
  * Request:

```python3
{
  name: "Spring Demo Tour",
  shows: [
    { 
      date: "Apr 21, 2025",
      time: "8pm"
      location: "Austin, Tx",
    },
  ]
}
```

  * Response:

```python3
  tourId: 4
  name: "Spring Demo Tour",
  shows: [
    { 
      date: "Apr 21, 2025",
      time: "8pm"
      location: "Austin, Tx",
    },
  ]
```

### Delete A Tour

* A logged in artist can delete their own tours

  * `DELETE /api/tours/:tourId`
  * Requires authentication / authorization
  * Request:

```python3
{ tourId: 4 }
```

  * Response:

```python3
{ message: "Successfully deleted tour""
```

## Merch

### All Merch

* A user can view all of an artists merch

  * `GET /api/artists/:artistId/merch`

```python3
{
  merch: [
    { 
      name: "T-Shirt", 
      price: 20, 
      url: "feature coming soon" 
      imgUrl: "tshirt.img"
    },
    { 
      name: "Hoodie", 
      price: 25, 
      url: "feature coming soon",
      imgUrl: "img.url"
    },
  [
}
```

### One merch item

* A user can view a single merch items details

 * `GET /api/merch/:merchId`

```python3
{ 
  name: "T-Shirt", 
  price: 20, 
  url: "feature coming soon" 
  imgUrl: "tshirt.img"
},
```

### Add Merch

* A logged in artist can create new merch
  
  * `POST /api/merch/:merchId` 
  * Requires authentication / authorization
  * Request:

```python3
{
  name: "Sweatpants",
  url: "new.url,
  imgUrl: "img.url",
  artistId: 1
}
```

  * Response:

```python3
{
  id: 3
  name: "Sweatpants",
  url: "new.url,
  imgUrl: "img.url",
  artistId: 1
}
```

### Edit Merch by Id

* A logged in artist can edit existing merch
  
  * `POST /api/merch/:merchId` 
  * Requires authentication / authorization
  * Request:

```python3
{
  name: "Sweatpants",
  url: "new.url,
  imgUrl: "img.url"
  artistId: 1
}
```

  * Response:

```python3
  {
    id: 3,
    name: "Sweatpants",
    url: "new.url,
    imgUrl: "img.url",
    artistId: 1
  }
```

### Delete Merch

* A logged in artist can delete their own merch

  * `DELETE /api/merch/:merchId`
  * Requires authentication / authorization
  * Request:

```python3
{ merchId: 3 }
```

  * Response:

```python3
{ message: "Successfully deleted tour""
```