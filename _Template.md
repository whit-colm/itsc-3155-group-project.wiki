# METHOD `/url/{foo}/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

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
    -d '{"baz":true}'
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
- 401 Unauthorized 
- 403 Forbidden
- 404 Not found

## 200 OK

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

The request was understood, but the token included with the request does not have permission.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Examples

<details>
<summary><strong>Student makes request which requires Instructor permissions</strong></summary>

```json
{
    "permission": 4
}
```
</details>

## 404 Not found

The requested resource was not found by the server.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | no | - | Missing resource |

### Examples

<details>
<summary><strong>Resource "foobar" was requested but does not exist.</strong></summary>

```json
{
    "id": "foobar"
}
```
</details>