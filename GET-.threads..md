# GET `/threads/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get a list of most recent threads in reverse chronological order.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `offset` | `number` | no | 0 | The offset of posts to be fetched, 0 being the most recent. |
| `limit` | `number` | no | 16 | The number of posts to be fetched, starting from the offset. **Must be in range `>= 1` to `<= 64`** |

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/threads/?offset=0&limit=3' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <VALID TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

Returns a list of thread summaries (thread summaries != threads)

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `threads` | `array` | yes | `[]threadsummary` sub-object | A list of the most recent thread summaries, see the thread summary sub-object. |

<details open>
<summary><code>thread summary</code> sub-object</summary>

A thread summary is a summary of a thread, intended to be embedded in the main threads view. As such it does not show the whole thread, only the title, a shortened version of the body text, the author, and the most recent engagement if applicable.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `threadID` | `string` | yes | Parseable UUID | The ID of the thread |
| `author` | `object` | yes | [`author`](json-author) | The author of the thread
| `title` | `string` | yes | - | The title of the thread |
| `bodyshort` | `string` | yes | - | The first 64 characters of the question's message body. |
| `date` | `number` | yes | - | The UNIX timestamp of the thread's publication |
| `tags` | `array` | yes | `[]string` | The [`tags`](GET-.objs.tags.) on the thread. |
| `lastinteraction` | `object` | no | `lastinteraction` | See last interaction sub-sub-object. Not included if no such object exists |

<details>
<summary><code>lastinteraction</code> sub-sub-object.</summary>

The last interaction sub-object is intended to show interaction with the thread. It is a summary of the most recent, non-hidden message submitted to the thread. If no further messages have been sent, or the only messages in the thread are hidden, this object will not be sent.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parseable UUID | The UUID of the message.
| `author` | `object` | yes | [`author`](json-author) | The message's author. |
| `date` | `number` | yes | - | The UNIX timestamp the message's publication. |
| `bodyshort` | `string` | yes | - | The first 32 characters of the message's body. |

</details>
</details>

### Examples
<details>
<summary><strong>offset is 0, limit is 3</strong></summary>

```json
{
    "threads": [
        {
            "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
            "author": {
                "uid": "josmith8",
                "displayname": "John Smith",
                "pronouns": "he/him"
            },
            "title": "Help with JSON in Python",
            "bodyshort": "Quisque ut aliquam orci. Mauris luctus lectus nec ultrices aucto",
            "date": 1708985368,
            "tags": [
                "Python"
            ],
            "lastinteraction": {
                "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
                "author": {
                    "uid": "jperez4",
                    "displayname": "Juan Pérez"
                },
                "date": 1708985767,
                "bodyshort": "Sed neque lorem, tempor non vest"
            }
        },
        {
            "threadID": "c529af0a-6e24-48d2-82fa-e2051795af41",
            "author": {
                "uid": "meiwang2",
                "displayname": "Meili Wang (王美丽)",
                "pronouns": "she/her"
            },
            "title": "Confused about merge sort",
            "bodyshort": "Donec scelerisque ante at molestie molestie. Proin ultrices eget",
            "date": 1708982509,
            "tags": [
                "Java",
                "ITCS-2214"
            ],
            "lastinteraction": null
        },
        {
            "threadID": "fe07ea65-3840-404b-94b5-d998fb9d3107",
            "author": {
                "uid": "sha3-256:88229aed6505e6158188a08ab47b78451e1b1a1693e2301237ac496695e88082",
                "pronouns": "they/them"
            },
            "title": "How do I initialize an int?",
            "bodyshort": "Donec rutrum purus sem. Donec et sagittis elit, et maximus arcu.",
            "date": 1708980376,
            "tags": [
                "Java",
                "ITSC-1212"
            ],
            "lastinteraction": {
                "id": "c301994f-8845-43a8-86dd-9fa3718b3a8a",
                "author": {
                    "uid": "amsharma9",
                    "displayname": "Aman Sharma",
                    "pronouns": "it/its"
                },
                "date": 1708980496,
                "bodyshort": "Donec eu sagittis leo. Morbi imp"
            }
        }
    ]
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
<summary>limit is set to 65</summary>

```json
{
    "error": "InvalidRequest"
}
```
</details>

<details>
<summary>No token is provided</summary>

```json
{
    "error": "InvalidToken"
}
```
</details>