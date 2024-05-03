# POST `/thread/{threadID}/new/`

> API Version: `askhole.dotfile.sh/v0alpha1`

Post a new message into a thread with given ID

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{threadID}` | - | The thread the new message is being posted into |

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `body` | string | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) Message body. |
| `reply` | string | no | `null` | UUID of message being replied to. If the ID is the thread's ID, this will be ignored. |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/thread/7badb517-ffc0-46bb-851d-a059b4e2a8c8/new/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"body":"U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3RpYnVsdW0gdWx0cmljaWVzLCB1bGxhbWNvcnBlciBuZWMgbmVxdWUu","reply":"d831b43e-ea68-4194-8b07-49660148c07b"}'
```

<details>
<summary><strong>Beautified version of above JSON</strong></summary>

```json
{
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