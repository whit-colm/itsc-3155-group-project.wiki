# METHOD `/url/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Lorem ipsum dolor sit amet

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `foo` | string | no | "" | Lorem ipsum dolor sit amet|

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/url/?foo' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `bar` | `boolean` | yes | - | Lorem ipsum dolor sit amet |

### Example

```json
{
    "bar": true
}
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