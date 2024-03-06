# POST `/objs/tags/new/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Create a new tag. 

Note that only users with **instructor** permissions can add/delete tags.

# Request

## URL Parameters

None

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `tag` | `string` | yes | - | The tag to be added. |

## Example:

```bash
curl -L -i -X METHOD 'https://askhole.example.tld/objs/tags/new/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"tag" "Rust"}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "tag": "Rust"
}
```
</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 
- 403 Forbidden

## 200 OK

The tag has been successfully added, returns the added tag.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `tag` | `string` | yes | Provided value | The newly added tag |

### Examples

<details>
<summary><strong>The tag `# Rust` is added</strong></summary>

Lorem ipsum

```json
{
    "tag": "rust"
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
<summary><strong>Student or TA makes request.</strong></summary>

```json
{
    "permission": 4
}
```
</details>