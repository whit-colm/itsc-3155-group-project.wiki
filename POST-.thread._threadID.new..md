# POST `/thread/{threadID}/new/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Post a new message into a thread with given ID

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `thread` | string | yes | - | UUID of thread message is sent to. |
| `body` | string | yes | - | base64 encoded message body. Cannot be blank. |
| `reply` | string | no | `null` | UUID of message being replied to. If the ID is the thread's ID, this will be ignored. |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/threads/message/new/' \
    -H 'Content-Type: application/json'
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"thread":"7badb517-ffc0-46bb-851d-a059b4e2a8c8","body":"U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3RpYnVsdW0gdWx0cmljaWVzLCB1bGxhbWNvcnBlciBuZWMgbmVxdWUu","reply":"d831b43e-ea68-4194-8b07-49660148c07b"}'
```

<details>
<summary><strong>Beautified version of above JSON</strong></summary>

```json
{
    "thread": "7badb517-ffc0-46bb-851d-a059b4e2a8c8"
    "body": "U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3RpYnVsdW0gdWx0cmljaWVzLCB1bGxhbWNvcnBlciBuZWMgbmVxdWUu",
    "reply": "d831b43e-ea68-4194-8b07-49660148c07b"
}
```

</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized
- 404 Not Found

### 200 OK

Returns the posted message

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `object` | yes | [`message`](json-message) | The newly created message. |

### Examples
<details>
<summary><strong>Thread from above request (assume barer token is for Juan Pérez [i.e. "SnVhbiBQw6lyZXo"])</strong></summary>

```json
{
    "message": {
        "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "jperez4",
            "displayname": "SnVhbiBQw6lyZXo"
        },
        "date": 1708985767,
        "votes": 0,
        "reply": "d831b43e-ea68-4194-8b07-49660148c07b",
        "content": "U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3RpYnVsdW0gdWx0cmljaWVzLCB1bGxhbWNvcnBlciBuZWMgbmVxdWUu",
        "hidden": false
    }
}
```
</details>

## 400 Bad Request

Catch-all return code.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

### Examples

<details>
<summary><strong>Corrupted or malformed JSON</strong></summary>

```json
{
    "message": "JSON could not be parsed"
}
```
</details>

## 401 Unauthorized

Returned when no token was sent or the token sent was invalid.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

### Examples

<details>
<summary><strong>No token was sent in header</strong></summary>

```json
{
    "message": "No token associated with request"
}
```
</details>