# GET `/thread/{threadID}/`

Get a thread by its unique identifier (UUID)

# Request

## URL Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `{threadID}` | string | yes | - | The UUID of the thread |

## Example

```bash
curl -L -i -X GET 'https://askhole.example.tld/thread/7badb517-ffc0-46bb-851d-a059b4e2a8c8/ \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found

## 200 OK

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `title` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The title of the thread |
| `question` | `object` | yes | [`message`](json-message) | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) the question at the top of the thread. |
| `responses` | `array` | yes | <code>[]<a href='json-message'>message</a></code> | An array of all responses (`message`s) to the question. |
| `communityaward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "community award". |
| `authoraward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "author's award". |
| `instructoraward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "instructor award". |
| `tags` | `array` | yes | [`tags`](GET-.objs.tags.) | The selected tags for the post. | 


### Example

<details>
<summary><b>Professor/Administrator view</b></summary>

Professors de-anonymize users and can see hidden messages. Please see the common [`message`](json-message) object for more info.

```json
{
    "title": "SGVscCB3aXRoIEpTT04gaW4gUHl0aG9u",
    "anonymous": true,
    "question": {
        "id": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "josmith8",
            "displayname": "Sm9obiBTbWl0aA",
            "pronouns": "aGUvaGlt"
        },
        "date": 1708985368,
        "votes": 0,
        "reply": null,
        "content": "UXVpc3F1ZSB1dCBhbGlxdWFtIG9yY2kuIE1hdXJpcyBsdWN0dXMgbGVjdHVzIG5lYyB1bHRyaWNlcyBhdWN0b3Iu",
        "hidden": false
    },
    "responses": [
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "emuster2",
                "displayname": "RXJpa2EgTXVzdGVybWFubg",
                "pronouns": "c2hlL2hlcg"
            },
            "date": 1708985767,
            "votes": 2,
            "reply": null,
            "content": "UGhhc2VsbHVzIHNpdCBhbWV0IGF1Y3RvciBtaS4gUGVsbGVudGVzcXVlIGV1aXNtb2QgdnVscHV0YXRlIGNvbW1vZG8u",
            "hidden": true
        },
        {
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
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "jperez4",
                "displayname": "SnVhbiBQw6lyZXo"
            },
            "date": 1708985767,
            "votes": 4,
            "reply": "d831b43e-ea68-4194-8b07-49660148c07b",
            "content": "U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3RpYnVsdW0gdWx0cmljaWVzLCB1bGxhbWNvcnBlciBuZWMgbmVxdWUu",
            "hidden": false
        }
    ],
    "communityaward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "authoraward": "d831b43e-ea68-4194-8b07-49660148c07b",
    "instructoraward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "tags": [
        "Python"
    ]
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

## 401 Unauthorized

Returned when no token was sent or the token sent was invalid

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional errors notes |

### Examples

<details>
<summary><strong>No token was sent in header</strong></summary>

```json
{
    "message": "No token associated with request"
}
```
</details>

## 403 Unauthorized

In the event a thread has been hidden, students who are not the OP will be given a 403 if attempting to access the thread. Professors, TAs, and the OP of the thread will get a 200 described above.
| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Example

<details>
<summary><strong>Student makes request to a hidden thread</strong></summary>

```json
{
    "permission": 2
}
```

</details>

## 404 Not Found

A 404 will be returned if no thread with id `:id` exists.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | - | The ID of the requested thread |

### Example

<details>
<summary><strong>Example</strong></summary>

```json
{
    "id": "d831b43e-ea68-4194-8b07-49660148c07b"
}
```

</details>