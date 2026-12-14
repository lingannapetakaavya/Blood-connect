# BloodConnect API
All endpoints are accessed through `http://localhost:8080`. Protected endpoints require `Authorization: Bearer <JWT>`.

## Auth
- `POST /auth/register`
- `POST /auth/login`

## Donor
- `POST /users/donor-profile`
- `GET /users/me/donor-profile`
- `PUT /users/me/donor-availability?available=true|false`
- `GET /users/donors/eligible?bloodGroup=A%2B`
- `GET /users/donors/{userId}`

## Blood requests
- `POST /requests`
- `GET /requests/mine`
- `GET /requests/{id}`
- `PUT /requests/{id}/cancel`

The authenticated user ID is taken from the JWT by the gateway; clients do not send `requesterId`.

## Matching
`GET /matching/nearby?bloodGroup=A%2B&latitude=17.3850&longitude=78.4867`

Matching applies ABO/Rh donor compatibility and a 5 km radius, returning donor ID, blood group and distance only.

## Responses
- `POST /responses` with `{ "requestId": 10, "response": "ACCEPTED" }`
- `GET /responses/request/{requestId}`
- `GET /responses/mine`

The donor ID is taken from the authenticated JWT.

## Notifications
- `GET /notifications`
- `PUT /notifications/{id}/read`

Kafka topics: `blood-request-created`, `donor-match-found`, `donor-response-created`.
