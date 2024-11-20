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

## Tours

### All Tours

* A user can view all tours and their associated artists

  * `GET /api/tours`

```python3
{
  tours: [
    { name: "Still kickin' Tour", artistName: "Santana" }
    { name: "Spring 2025", artistName: "Burrell" }
  [
}
```

### One Tour

* A user can view all shows in a tour

  * `GET /api/tours/:tourId/dates`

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
  tourId: 4
  name: "Demo Tour",
  artistId: 1,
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

