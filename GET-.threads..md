# GET `/threads/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get a list of most recent threads in reverse chronological order.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `offset` | number | no | 0 | The offset of posts to be fetched, 0 being the most recent. |
| `limit` | number | no | 25 | The number of posts to be fetched, starting from the offset. **Must be in range `>= 1` to `<= 25` |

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

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `threads` | `[]object` | yes | - | An array of threads, see [GET `/thread/:id`]() |

### Example

```json
{}
```

## 400 Bad Request

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidRequest`, `InvalidToken` | The error type |
| `message` | `string` | no | - | Additional errors notes |

### Example

```json
{
    "error": "InvalidRequest"
}
```