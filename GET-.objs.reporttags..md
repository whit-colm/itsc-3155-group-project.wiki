# GET `/objs/reporttags/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Get a list of report tags. Report tags are attached to [reports](json-report) as a specified reason for the report.

**NOTE:** Report tags will be hard-coded in this version. In a hypothetical production environment they could be changed in the same way thread tags can.

# Request

## URL Parameters

None

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/objs/reporttags/' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
```

# Responses

Type: `application/json`

- 200 OK
- 401 Unauthorized

## 200 OK

Returns the list of report tags

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `tags` | `array` | yes | - | A list of all defined report tags |

### Examples

<details>
<summary><strong>All report tags</strong></summary>

```json
{
    "tags": [
        "Suspected violation of academic integrity",
        "Offensive or inappropriate behavior",
        "Hate speech",
        "Spam",
        "Promotion of illegal activities",
        "Something else"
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