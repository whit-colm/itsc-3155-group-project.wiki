# GET `/thread/{threadID}/`

Get a thread by its unique identifier (UUID)

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `threadID` | string | yes | - | The UUID of the thread |

### Example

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
- 404 Not Found

## 200 OK

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `title` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The title of the thread |
| `question` | `object` | yes | [`message`](json-message) | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) the question at the top of the thread. |
| `responses` | `[]object` | yes | <code>[]<a href='json-message'>message</a></code> | An array of all responses (`message`s) to the question. |
| `communityaward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "community award". |
| `authoraward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "author's award". |
| `instructoraward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "instructor award". |
| `tags` | `[]string` | yes | [`tags`](GET-.objs.tags.) | The selected tags for the post. | 


### Example

<details>
<summary><b>Professor/Administrator view</b></summary>

Professors de-anonymize users and can see hidden messages. Please see the common [`message`](json-message) object for more info.

```json
{
    "title": "Help with JSON in Python",
    "anonymous": true,
    "question": {
        "id": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "josmith8",
            "displayname": "John Smith",
            "pronouns": "he/him"
        },
        "date": 1708985368,
        "votes": 0,
        "reply": null,
        "content": "Quisque ut aliquam orci. Mauris luctus lectus nec ultrices auctor.",
        "hidden": false
    },
    "responses": [
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "emuster2",
                "displayname": "Erika Mustermann",
                "pronouns": "she/her"
            },
            "date": 1708985767,
            "votes": 2,
            "reply": null,
            "content": "Phasellus sit amet auctor mi. Pellentesque euismod vulputate commodo.",
            "hidden": true
        },
        {
            "id": "d831b43e-ea68-4194-8b07-49660148c07b",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "sorudai0",
                "displayname": "Seán Ó Rudaí",
                "pronouns": "they/them"
            },
            "date": 1708986722,
            "votes": 1,
            "reply": null,
            "content": "Nunc et felis vitae ligula accumsan lobortis pharetra sit amet enim. Etiam sit amet augue sit amet massa semper tristique.",
            "hidden": false
        },
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "jperez4",
                "displayname": "Juan Pérez"
            },
            "date": 1708985767,
            "votes": 4,
            "reply": "d831b43e-ea68-4194-8b07-49660148c07b",
            "content": "Sed neque lorem, tempor non vestibulum ultricies, ullamcorper nec neque.",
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

Catch-all for a borked request otherwise not caught by 401 or 404.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidRequest`, `InvalidToken` | The error type |
| `message` | `string` | no | - | Additional error notes |

### Example

<details>
<summary><strong>Example</strong></summary>

```json
{
    "error": "InvalidToken",
    "message": "No authorization token provided"
}
```

</details>

## 401 Unauthorized

In the event a thread has been hidden, students who are not the OP will be given a 401 if attempting to access the thread. Professors, TAs, and the OP of the thread will get a 200 described above.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | - | The hidden thread |

### Example

<details>
<summary><strong>Example</strong></summary>

```json
{
    "id": "d831b43e-ea68-4194-8b07-49660148c07b"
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