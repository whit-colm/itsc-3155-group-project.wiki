# POST `/threads/new/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Post a new thread (question) into the feed.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `title` | `string` | yes | - | The title of the thread. Cannot be blank. |
| `body` | `string` | yes | - | The body of the thread. Cannot be blank. |
| `anonymous` | `boolean` | yes | false | If the thread's OP should be shown as anonymous. |
| `tags` | `array` | yes | `[]string` | A list of [`tags`](GET-.objs.tags.) for the post, tags not in the system list will be ignored, at least one must be included. |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/threads/new' \
    -H 'Content-Type: application/json'
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"title":"Help with JSON in Python","body":"Quisque ut aliquam orci. Mauris luctus lectus nec ultrices auctor.","anonymous":false,"tags":["Python"]}'
```

<details>
<summary>Beautified version of above json</summary>

```json
{
    "title": "Help with JSON in Python",
    "body": "Quisque ut aliquam orci. Mauris luctus lectus nec ultrices auctor.",
    "anonymous": false,
    "tags": [
        "Python"
    ]
}
```

</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

Returns the newly created [thread object](GET-.thread._id.#200-ok).

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `-` | `object` | yes | [valid `thread` object](GET-.thread._id.#200-ok) | The newly created thread object. |

### Examples
<details>
<summary>Example</summary>

```json
{
    "title": "Help with JSON in Python",
    "anonymous": false,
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
    "responses": [],
    "communityAward": null,
    "authorAward": null,
    "instructorAward": null,
    "tags": [
        "Python"
    ]
}
```
</details>

## 400 Bad Request

Catch-all failure.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidRequest`, `InvalidToken` | The error type |
| `message` | `string` | no | - | Additional errors notes |

### Examples
<details>
<summary>Example</summary>

```json
{
    "error": "InvalidRequest"
}
```
</details>