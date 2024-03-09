# POST `/thread/{threadID}/award/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Award a message in thread with ID `{threadID}`. The type of award granted is determined by the permissions associated with the user token.

In the event the user giving the award is the OP *and* an IA, they will award the Author Award.

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{threadID}` | - | The ID of the thread being awarded |

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `id` | `string` | yes | - | The UUID of the message being awarded |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/thread/7badb517-ffc0-46bb-851d-a059b4e2a8c8/award/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"id":"d831b43e-ea68-4194-8b07-49660148c07b"}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "id": "d831b43e-ea68-4194-8b07-49660148c07b"
}
```
</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 
- 403 Forbidden
- 404 Not found

## 200 OK

Returns the newly awarded message and the type of award granted

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `object` | yes | - | The message receiving the award |
| `award` | `string` | yes | `CommunityAward` XOR `AuthorAward` XOR `InstructorAward` | The type of award given. Note that no user should be able to give the `CommunityAward`. |

### Examples

<details>
<summary><strong>Author award granted</strong></summary>

Lorem ipsum

```json
{
    "message": {
        "id": "d831b43e-ea68-4194-8b07-49660148c07b",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "sorudai0",
            "displayname": "U2XDoW4gw5MgUnVkYcOt",
            "pronouns": "dGhleS90aGVt"
        },
        "date": 1708986722,
        "votes": 1,
        "reply": null,
        "content": "TnVuYyBldCBmZWxpcyB2aXRhZSBsaWd1bGEgYWNjdW1zYW4gbG9ib3J0aXMgcGhhcmV0cmEgc2l0IGFtZXQgZW5pbS4gRXRpYW0gc2l0IGFtZXQgYXVndWUgc2l0IGFtZXQgbWFzc2Egc2VtcGVyIHRyaXN0aXF1ZS4",
        "hidden": false
    },
    "award": "AuthorAward"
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

## 403 Forbidden

An award was attempted to be granted by a user who is neither the OP nor an instructor; or an award was attempted to be granted to a hidden message.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Examples

<details>
<summary><strong>Non-OP Student attempts to give an award</strong></summary>

```json
{
    "permission": 2
}
```
</details>

## 404 Not found

Award was given to a message which does not exist, or to message in thread which does not exist.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidThread`, `InvalidMessage` | The missing element |
| `uuid` | `string` | yes | Parseable UUID | The UUID of the missing component |

### Examples

<details>
<summary><strong>Thread does not exist</strong></summary>

```json
{
    "error": "InvalidThread",
    "uuid": "7badb517-ffc0-46bb-851d-a059b4e2a8c8"
}
```
</details>

<details>
<summary><strong>Thread exists, message does not</strong></summary>

```json
{
    "error": "InvalidMessage",
    "uuid": "62ad4157-4094-4394-86e4-251e7d995b3a"
}
```
</details>