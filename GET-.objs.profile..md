# GET `/objs/profile/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get information regarding the user associated with the given token

# Request

| **Property** | **Default** | **Description** |
|:--:|:--|:--|

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/objs/profile/' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
```

# Responses

Type: `application/json`

- 200 OK
- 401 Unauthorized 

## 200 OK

Sends user information

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `uid` | `string` | yes | System UID format | The UID of the token making the call (think NinerNET ID) |
| `displayname` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The user's display name |
| `pronouns` | `string` | no | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) User's pronouns, if set. |
| `permissions` | `number` | yes | [permission octal](comment-permissions) | Permission octal associated with the user |
| `threads` | `array` | no | `[]Parseable UUID` | The list of threads the user has authored |
| `tags` | `array` | no | `[]tags` | The list of tags the user is subscribed to. |

### Examples

<details>
<summary><strong>Getting the profile of John Smith [he/him] (josmith8), a student</strong></summary>

Lorem ipsum

```json
{
    "uid": "josmith8",
    "displayname": "Sm9obiBTbWl0aA",
    "pronouns": "aGUvaGlt",
    "permissions": 1,
    "threads": [
        "7badb517-ffc0-46bb-851d-a059b4e2a8c8"
    ],
    "tags": [
        "Python",
        "ITSC-1213"
    ]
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