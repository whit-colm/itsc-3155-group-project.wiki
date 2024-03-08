# POST `/thread/{threadID}/{msgID}/vote/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Change the vote on a message.

# Request

## Request Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{threadID}` | - | The UUID of thread where the message is located. |
| `{msgID}` | - | The UUID of the message being voted on. |

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `vote` | `boolean` | no | true | The new value to vote (`true` adds the vote, `false` removes the vote) |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/7badb517-ffc0-46bb-851d-a059b4e2a8c8/62ad4157-4094-4394-86e4-251e7d995b3a/vote' \
    -H 'Accept: application/json' \
    -H 'Content-Type: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"vote":true}'
```

<details>
<summary>Beautified version of above json</summary>

```json
{
    "vote": true
}
```
</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found

### 200 OK

Returns the change in votes

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `delta` | `number` | yes | `-1` OR `0` OR `1` | The difference in the vote count after the request. |

### Examples

<details>
<summary><strong>User voted for first time on a post</strong></summary>

There was no value before, so 1 was added to the vote total.

```json
{
    "delta": 1
}
```
</details>

<details>
<summary><strong>User retracts a vote from a post they already voted on</strong></summary>

One vote was removed from the post.

```json
{
    "delta": -1
}
```
</details>

<details>
<summary><strong>User attempts to vote again on a post they voted on</strong></summary>

The vote count is unchanged.

```json
{
    "delta": 0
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

Student attempted to vote on message which has been hidden. Only Instructors, IAs, and the message's author may see (more importantly interact) with a hidden message.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Examples

<details>
<summary><strong>Student who is not the OP attempts to vote on hidden messsage</strong></summary>

```json
{
    "permission": 2
}
```
</details>

## 404 Not Found

Sent if no thread or message with provided ID exists.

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