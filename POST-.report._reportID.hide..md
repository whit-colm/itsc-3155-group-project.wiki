# POST `/report/{reportID}/hide/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

System hide (or un-hide) the message associated with report `{reportID}`

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{reportID}` | - | The UUID of the report |

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `hide` | `boolean` | yes | true | Set the new `hidden` value of the report's message. |

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/report/050f3866-607e-4e4f-b701-ab746f6f165e/hide/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"hide":true}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "hide": true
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

The message after the request. 

Note that if `{"hide":true}` is set for an already hidden message, or `{"hide":false}` for an unhidden one, no change will be made.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `object` | yes | [message object](json-message) | The  |

### Examples

<details>
<summary><strong>A message after {"hide":true}.</strong></summary>

```json
{
    "message": {
        "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
        "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
        "author": {
            "uid": "emuster2",
            "displayname": "RXJpa2EgTXVzdGVybWFubg",
            "pronouns": "c2hlL2hlcg"
        },
        "date": 1708985767,
        "votes": 2,
        "reply": null,
        "content": "UGhhc2VsbHVzIHNpdCBhbWV0IGF1Y3RvciBtaS4gUGVsbGVudGVzcXVlIGV1aXNtb2QgdnVscHV0YXRlIGNvbW1vZG8u",
        "hidden": true
    }
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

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

Returned when no token was sent or the token sent was invalid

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
<summary><strong>Student or IA attempts to hide message</strong></summary>

```json
{
    "permission": 4
}
```
</details>

## 404 Not found

No report with `{reportID}` was found.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | no | - | Missing resource |

### Examples

<details>
<summary><strong>Report with ID <code>60b9b55e-15cf-4631-9623-aa7fe9f29968</code> was requested, but does not exist.</strong></summary>

```json
{
    "id": "60b9b55e-15cf-4631-9623-aa7fe9f29968"
}
```
</details>