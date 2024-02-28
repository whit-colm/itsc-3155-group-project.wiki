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
curl -L -i -X POST 'https://askhole.example.tld/threads/message/new' \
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
- 404 Not Found

### 200 OK

Returns the posted message

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `-` | `object` | yes | [`message`](json-message) | The newly created message. |

### Examples
<details>
<summary><strong>Thread from above request (assume barer token is for Juan Pérez [i.e. "SnVhbiBQw6lyZXo"])</strong></summary>

```json
{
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
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidRequest`, `InvalidToken` | The error type |
| `message` | `string` | no | - | Additional errors notes |

### Examples

<details>
<summary><strong>bad JSON</strong></summary>

```json
{
    "error": "InvalidRequest"
}
```
</details>

<details>
<summary><strong>No attached token</strong></summary>

```json
{
    "error": "InvalidToken"
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parseable UUID | The ID of the non-existent thread being messaged |

### Examples

<details>
<summary><strong>No thread with ID exists</strong></summary>

```json
{
    "id": "ae9d029b-603d-4b0a-87d6-9f8b784d985a"
}
```
</details>