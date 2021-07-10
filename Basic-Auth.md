## Basic Authentication

Basic authentication with simple base64 encoding/decoding into the header.

|   **Base URL**    |          `http://localhost:3000` _default_ _can change on `.env`_          |
| :---------------: | :------------------------------------------------------------------------: |
| **API Endpoint**  |                                    `/`                                     |
|    **Method**     |                                   `GET`                                    |
| **Authorization** | `Basic Auth` `Authorization: Basic <BASE64_ENCODED_USERNAME_AND_PASSWORD>` |

## Success Response `200 OK`

**Response Body**

```json
[
  {
    "id": 1,
    "name": "Milk"
  },
  {
    "id": 2,
    "name": "Cheese"
  }
]
```

## Error Response `401 Unauthorized`

- **Condition**: Authorization header missing

  **Response**:

  ```json
  {
    "error": "Authorization header missing!"
  }
  ```

- **Condition** : Incorrect authorization type

  **Response** :

  ```json
  {
    "error": "Incorrect authorization type"
  }
  ```

- **Condition**: Header incorrect credential

  **Response**:

  ```json
  {
    "error": "Header incorrect credential!"
  }
  ```

- **Condition**: Username incorrect!

  **Response**:

  ```json
  {
    "error": "Username incorrect!"
  }
  ```

- **Condition**: Password incorrect

  **Response**:

  ```json
  {
    "error": "Password incorrect!"
  }
  ```
