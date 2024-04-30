# POST `/threads/new/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Post a new thread (question) into the feed.

# Request

## URL Parameters

None

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `title` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The title of the thread. Cannot be blank. |
| `body` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The body of the thread. Cannot be blank. |
| `anonymous` | `boolean` | yes | false | If the thread's OP should be shown as anonymous. |
| `tags` | `array` | yes | `[]string` | A list of [`tags`](GET-.objs.tags.) for the post, tags not in the system list will be ignored, at least one must be included. |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/threads/new/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"title":"SGVscCB3aXRoIEpTT04gaW4gUHl0aG9u","body":"UXVpc3F1ZSB1dCBhbGlxdWFtIG9yY2kuIE1hdXJpcyBsdWN0dXMgbGVjdHVzIG5lYyB1bHRyaWNlcyBhdWN0b3Iu","anonymous":false,"tags":["Python"]}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "title": "SGVscCB3aXRoIEpTT04gaW4gUHl0aG9u",
    "body": "UXVpc3F1ZSB1dCBhbGlxdWFtIG9yY2kuIE1hdXJpcyBsdWN0dXMgbGVjdHVzIG5lYyB1bHRyaWNlcyBhdWN0b3Iu",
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
- 401 Unauthorized

### 200 OK

Returns the newly created [thread object](GET-.thread._id.#200-ok).

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `thread` | `object` | yes | [valid `thread` object](GET-.thread._id.#200-ok) | The newly created thread object. |

### Examples
<details>
<summary>Example</summary>

```json
{
    "thread": {
        "title": "SGVscCB3aXRoIEpTT04gaW4gUHl0aG9u",
        "anonymous": false,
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
        "responses": [],
        "communityAward": null,
        "authorAward": null,
        "instructorAward": null,
        "tags": [
            "Python"
        ]
    }
}
```
</details>

## 400 Bad Request

Catch-all failure.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

### Examples

<details>
<summary>Corrupted or malformed JSON</summary>

```json
{
    "message": "JSON could not be parsed"
}
```
</details>

## 401 Unauthorized

Returned when no token was sent or the token sent was invalid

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