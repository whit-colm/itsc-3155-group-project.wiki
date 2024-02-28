# GET `/objs/uid/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get the UID associated with the user's token.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/objs/uid' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

Lorem ipsum dolor sit amet

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `uid` | `string` | yes | System UID format | The UID of the token making the call (think NinerNET ID) |

### Examples
<details>
<summary><strong>Successful request</strong></summary>

```json
{
    "uid": "josmith8"
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `error` | `string` | yes | `InvalidToken` | If no token was provided |

### Examples
<details>
<summary><strong>No token provided</strong></summary>

```json
{
    "error": "InvalidToken"
}
```
</details>