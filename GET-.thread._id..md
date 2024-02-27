# GET `/thread/:id`

Get a thread by its unique identifier (ID)

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `id` | string | yes | - | The ID of the thread |

### Example

```bash
curl -L -i -X GET 'https://askhole.example.tld/thread/7badb517-ffc0-46bb-851d-a059b4e2a8c8 \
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
| `title` | `string` | yes | - | The title of the thread
| `question` | `object` | yes | see below | the question at the top of the thread. See the message sub-object below. |
| `responses` | `[]object` | yes | - | An array of all responses (messages) to the question. See the message sub-object below. |
| `communityAward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "community award". |
| `authorAward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "author's award". |
| `instructorAward` | `string` | no | Parsable UUID | The ID of the message in the thread which has the "instructor award". |
| `tags` | `[]string` | yes | [tags](GET-.objs.tags.) | A tag notes the topic of the post, such as language used and class section. | 

<details>
<summary><code>message</code> sub-object</summary>

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parsable UUID | The unique ID of the message. |
| `threadID` | `string` | yes | Parsable UUID | The unique ID of the thread the message is posted in. For the question, this and `id` are the same. |
| `author` | `object` | yes | see author sub-sub object | Information regarding author of the thread |
| `date` | `number` | yes | - | The [UNIX Timestamp](https://en.wikipedia.org/wiki/Unix_time) (i.e. number of seconds since 01 Jan, 1970 UTC) of the creation of the message. |
| `votes` | `number` | no | >= 0 | Number of votes on the post. Questions do not get voted on and will always return null. |
| `content` | `string` | yes | - | The text of the message comment. |
| `hidden` | `boolean` | yes | - | If the message has been hidden due to potential violations of conduct. If set, then a message's content, author, and votes fields will be default values for all users other than the OP of the hidden message, IAs, Instructors, and Administrators. |

<details>
<summary><code>author</code> sub-sub-object</summary>

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `uid` | `string` | yes | [User ID](GET-.user._id.) or sha256 | The user ID of the author, if the question was asked anonymously or was hidden, it may instead be a hash to allow multiple comments from the same anonymous user to be linked to one another without de-anonymizing them. |
| `displayname` | `string` | no | - | The display name of the author (e.g. "John Doe"). Not sent in the event the user cannot de-anonymize users/view hidden messages respectively. |
| `pronouns` | `string` | no | - | Chosen pronouns of the user, anonymous users will always have they/them pronouns. |

</details>

</details>


### Examples

<details>
<summary><b>Professor/Administrator view</b></summary>

Professors de-anonymize users and can see hidden messages.

```json
{
    "title": "Help with JSON",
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
        "content": "Proin pulvinar eget mauris nec faucibus. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. In nec eros vitae nibh posuere cursus nec eu metus.",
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
            }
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
    "communityAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "authorAward": "d831b43e-ea68-4194-8b07-49660148c07b"
    "instructorAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "tags": [
        "ITSC-3155",
        "Java",
        "JSON"
    ]
}
```
</details>

<details>
<summary><b>IA view</b></summary>

Instructional assistants (tutors, TAs) will see anonymized users, but can still see hidden messages.

```json
{
    "title": "Help with JSON",
    "anonymous": true,
    "question": {
        "id": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "sha3-256:156423b16d1663fe52c544bcaef5a9ef3c5bc1e78395fc15342655ba99580486",
            "pronouns": "they/them"
        },
        "date": 1708985368,
        "votes": 0,
        "reply": null,
        "content": "Proin pulvinar eget mauris nec faucibus. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. In nec eros vitae nibh posuere cursus nec eu metus.",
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
            }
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
    "communityAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "authorAward": "d831b43e-ea68-4194-8b07-49660148c07b"
    "instructorAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "tags": [
        "ITSC-3155",
        "Java",
        "JSON"
    ]
}
```
</details>

<details>
<summary><b>Student view (<i>not</i> OP)</b></summary>

Students will see anonymous users and cannot see hidden messages.

```json
{
    "title": "Help with JSON",
    "anonymous": true,
    "question": {
        "id": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "sha3-256:156423b16d1663fe52c544bcaef5a9ef3c5bc1e78395fc15342655ba99580486",
            "pronouns": "they/them"
        },
        "date": 1708985368,
        "votes": 0,
        "reply": null,
        "content": "Proin pulvinar eget mauris nec faucibus. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. In nec eros vitae nibh posuere cursus nec eu metus.",
        "hidden": false
    },
    "responses": [
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "sha3-256:38e7e2882df68eff57455263b35f3340a38a22f6e891772b019e5653eb969907",
            },
            "date": 1708985767,
            "votes": 2,
            "reply": null,
            "content": "",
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
    "communityAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "authorAward": "d831b43e-ea68-4194-8b07-49660148c07b"
    "instructorAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "tags": [
        "ITSC-3155",
        "Java",
        "JSON"
    ]
}
```
</details>

<details>
<summary><b>Student view (OP)</b></summary>

Students who are the OP of the thread will see their authorship, but cannot see hidden messages.

```json
{
    "title": "Help with JSON",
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
        "content": "Proin pulvinar eget mauris nec faucibus. Class aptent taciti sociosqu ad litora torquent per conubia nostra, per inceptos himenaeos. In nec eros vitae nibh posuere cursus nec eu metus.",
        "hidden": false
    },
    "responses": [
        {
            "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "sha3-256:38e7e2882df68eff57455263b35f3340a38a22f6e891772b019e5653eb969907",
            },
            "date": 1708985767,
            "votes": 2,
            "reply": null,
            "content": "",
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
    "communityAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "authorAward": "d831b43e-ea68-4194-8b07-49660148c07b"
    "instructorAward": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "tags": [
        "ITSC-3155",
        "Java",
        "JSON"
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