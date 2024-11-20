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
