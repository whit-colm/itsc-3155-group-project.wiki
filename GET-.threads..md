# GET `/threads/`

> API Version: `askhole.api.dotfile.sh/v0alpha1`

Get a list of most recent threads in reverse chronological order.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `offset` | `number` | no | 0 | The offset of posts to be fetched, 0 being the most recent. |
| `limit` | `number` | no | 20 | The number of posts to be fetched, starting from the offset. **Must be in range `>= 1` to `<= 100`** |
| `tags` | `string` | no | - | A comma separated list of tags. Only posts with at least one of the tags will be shown ("OR") |

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/threads?offset=0&limit=3&tags=Java,ITSC-1212' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 401 Bad Request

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
| `title` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) Title of the thread |
| `bodyshort` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) First 64 characters [when decoded] of the question's message body. |
| `date` | `number` | yes | - | The UNIX timestamp of the thread's publication |
| `tags` | `array` | yes | `[]string` | The [`tags`](GET-.objs.tags.) on the thread. |
| `anonymous` | `boolean` | yes | - | If the thread was posted anonymously. Regardless of value, the server will provide already-censored data appropriate to the permissions of the requesting user. |
| `lastinteraction` | `object` | no | `lastinteraction` | See last interaction sub-sub-object. Not included if no such object exists |

<details>
<summary><code>lastinteraction</code> sub<sup>2</sup>-object.</summary>

The last interaction sub-object is intended to show interaction with the thread. It is a summary of the most recent, non-hidden message submitted to the thread. If no further messages have been sent, or the only messages in the thread are hidden, this object will not be sent.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parseable UUID | The UUID of the message.
| `author` | `object` | yes | [`author`](json-author) | The message's author. |
| `date` | `number` | yes | - | The UNIX timestamp the message's publication. |
| `bodyshort` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The first 32 characters [when decoded] of the message's body. |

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
                "displayname": "Sm9obiBTbWl0aA==",
                "pronouns": "aGUvaGlt"
            },
            "title": "SGVscCB3aXRoIEpTT04gaW4gUHl0aG9u",
            "bodyshort": "UXVpc3F1ZSB1dCBhbGlxdWFtIG9yY2kuIE1hdXJpcyBsdWN0dXMgbGVjdHVzIG5lYyB1bHRyaWNlcyBhdWN0bw==",
            "date": 1708985368,
            "tags": [
                "Python"
            ],
            "lastinteraction": {
                "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
                "author": {
                    "uid": "jperez4",
                    "displayname": "SnVhbiBQw6lyZXo="
                },
                "date": 1708985767,
                "bodyshort": "U2VkIG5lcXVlIGxvcmVtLCB0ZW1wb3Igbm9uIHZlc3Q="
            }
        },
        {
            "threadID": "c529af0a-6e24-48d2-82fa-e2051795af41",
            "author": {
                "uid": "meiwang2",
                "displayname": "TWVpbGkgV2FuZyAo546L576O5Li9KQ==",
                "pronouns": "c2hlL2hlcg=="
            },
            "title": "Q29uZnVzZWQgYWJvdXQgbWVyZ2Ugc29ydA==",
            "bodyshort": "RG9uZWMgc2NlbGVyaXNxdWUgYW50ZSBhdCBtb2xlc3RpZSBtb2xlc3RpZS4gUHJvaW4gdWx0cmljZXMgZWdldA==",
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
                "pronouns": "dGhleS90aGVt"
            },
            "title": "SG93IGRvIEkgbWFrZSBhbiBpbnQ/",
            "bodyshort": "RG9uZWMgcnV0cnVtIHB1cnVzIHNlbS4gRG9uZWMgZXQgc2FnaXR0aXMgZWxpdCwgZXQgbWF4aW11cyBhcmN1Lg==",
            "date": 1708980376,
            "tags": [
                "Java",
                "ITSC-1212"
            ],
            "lastinteraction": {
                "id": "c301994f-8845-43a8-86dd-9fa3718b3a8a",
                "author": {
                    "uid": "amsharma9",
                    "displayname": "QW1hbiBTaGFybWE=",
                    "pronouns": "aXQvaXRz"
                },
                "date": 1708980496,
                "bodyshort": "RG9uZWMgZXUgc2FnaXR0aXMgbGVvLiBNb3JiaSBpbXA="
            }
        }
    ]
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