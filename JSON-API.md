Bulkrax has a small JSON API for importers, authenticated with a shared token. This page explains how to call it and what works in Bulkrax 10.0. Exporters have no API.

**On this page**

* [Status in Bulkrax 10.0](#status-in-bulkrax-100)
* [Turning the API on](#turning-the-api-on)
* [Making a request](#making-a-request)
* [Endpoints](#endpoints)

# Status in Bulkrax 10.0

* **Reading importers works**: listing them and showing one.
* **Creating an importer through the API fails** with a server error (500, `undefined method 'id' for nil`), because a token request has no signed-in user to own the importer. Associating tokens with users is tracked in [#1237](https://github.com/samvera/bulkrax/issues/1237).
* **The token is not tied to a user.** Anyone holding it can list and read every importer, whoever owns it. Treat it as an administrator credential, and leave `BULKRAX_API_TOKEN` unset if you do not use the API.

Whether the API is worth keeping and documenting further is discussed in [#1054](https://github.com/samvera/bulkrax/issues/1054).

# Turning the API on

Set the environment variable `BULKRAX_API_TOKEN` to a long random value and restart the application. Without it, no API request is accepted.

# Making a request

Every request needs both headers, exactly as shown:

```
Content-Type: application/json
Authorization: Token: <the value of BULKRAX_API_TOKEN>
```

* The `Content-Type` must be exactly `application/json`. With anything added, such as `; charset=utf-8`, Bulkrax treats the request as coming from a browser, and the application's own sign-in applies.
* Note the colon after `Token`.

A wrong token is answered with 401 "Please supply the authorization token".

```bash
curl -H 'Content-Type: application/json' \
     -H "Authorization: Token: $BULKRAX_API_TOKEN" \
     https://repository.example.edu/importers
```

# Endpoints

| Request | Purpose | In Bulkrax 10.0 |
|---|---|---|
| `GET /importers` | List importers | Works; returns all importers |
| `GET /importers/:id` | Show an importer | Works |
| `POST /importers` | Create an importer | Fails (see above) |
| `PUT /importers/:id` | Update an importer | Not tested |
| `DELETE /importers/:id` | Delete an importer | Not tested |

In a multi-tenant Hyku, send the request to the tenant's own host name.
