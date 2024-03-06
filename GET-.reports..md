# GET `/reports/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get a chronological list of the most recent reports

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `?offset` | 0 | The offset of reports to be fetched, 0 being the most recent |
| `?limit` | 10 | The number of reports to be fetched, starting from the offset. **Must be in range `>= 1` to `<= 50` |

## Example:

```bash
curl -L -i -X METHOD 'https://askhole.example.tld/reports?offset=0&limit=3' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 
- 403 Forbidden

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

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional errors notes |

### Examples

<details>
<summary><strong>Corrupted JSON</strong></summary>

```json
{
    "message": "JSON could not be parsed"
}
```
</details>

## 401 Unauthorized

Sent when no token was sent or the token sent was invalid

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional errors notes |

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

The request was understood, but the token included with the request does not have permission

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