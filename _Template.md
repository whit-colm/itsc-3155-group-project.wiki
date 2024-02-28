# METHOD `/url/{foo}/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Lorem ipsum dolor sit amet

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{foo}` | - | A path parameter |
| `?bar` | qux | A query parameter |

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `baz` | `boolean` | yes | true | Lorem ipsum dolor sit amet |

## Example:

```bash
curl -L -i -X METHOD 'https://askhole.example.tld/url/{foo}/?bar=zop' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"baz" true}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "baz": true
}
```
</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

Lorem ipsum dolor sit amet

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `bar` | `boolean` | yes | - | Lorem ipsum dolor sit amet |

### Examples

<details>
<summary><strong>Scenario</strong></summary>

Lorem ipsum

```json
{
    "bar": true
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
<summary><strong>Corrupted JSON</strong></summary>

```json
{
    "error": "InvalidRequest"
}
```
</details>

<details>
<summary><strong>No token sent in request</strong></summary>

```json
{
    "error": "InvalidToken",
    "message": "Request did not have authorization."
}
```
</details>