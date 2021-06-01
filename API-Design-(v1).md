# API Design

This page details the API design plan for version 1 of the Grapefruit Forum API. The routes, functionality, and schema are currently constantly changing.

## Proposed API Routes

Below are the proposed API routes by resource for the `/v1` API.

### Member

- GET `/v1/member/{guid}` -> returns basic (non-private) details about the member by `GUID`
  - May not return member details if the member guid does not exist
- POST `/v1/member` -> for creating a member
  - Will require username, email, password (encrypted via HTTPS & with basic auth), and other details in POST body
  - Provided the username is not taken, the email is valid, etc, the member will be created

```
{
    "username": "fakeusername",
    "email": "example@gmail.com"
}
```

- PUT `/v1/member` -> for updating member details
  - Similar to the POST above, the PUT body will need certain details in order to update the member
  - Provided the username is not taken, the email is valid, etc, the member will be updated
- DELETE `/v1/member/{guid}` -> for deleting a member
  - Should only be able to be initiated by the authenticated member after an "are you sure?" dialog