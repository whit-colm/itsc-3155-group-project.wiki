# DELETE `/objs/tags/{tag}/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Delete the specified `{tag}` from the list of tags.

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{tag}` | - | The tag to be deleted |

## Example:

```bash
curl -L -i -X DELETE 'https://askhole.example.tld/objs/tags/ITSC-1212/' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized
- 404 Not Found

### 200 OK

The tag is successfully removed, the server responds with the now-removed tag.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `tag` | `string` | yes | - | The tag which has been deleted |

### Examples

<details>
<summary><strong>Tag `# ITSC-1212` has been deleted</strong></summary>

```json
{
    "tag": "ITSC-1212"
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

## 401 Unauthorized

Sent when no token was sent or the token sent was invalid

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

The request was understood, but the token included with the request does not have permission

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Examples

<details>
<summary><strong>Student or IA makes request</strong></summary>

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
| `tag` | `string` | no | - | Missing resource |

### Examples

<details>
<summary><strong>Request attempted to delete non-existent tag `# FooBar`.</strong></summary>

```json
{
    "tag": "FooBar"
}
```
</details>