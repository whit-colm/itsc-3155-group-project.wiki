# GET `/report/{reportID}/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Get a report by its associated reportID, useful in constructing a view for managing specific reports with moderation tools (e.g. the "hide" button or a link to the message being reported)

# Request

## URL Parameters

| **Property** | **Default** | **Description** |
|:--:|:--|:--|
| `{reportID}` | - | The ID of the report |

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/report/050f3866-607e-4e4f-b701-ab746f6f165e/' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 
- 403 Forbidden
- 404 Not found

## 200 OK

The report with ID was found, and is sent

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `report` | `object` | yes | [report object](json-report) | The report object with the ID `{reportID}` |

### Examples

<details>
<summary><strong>Example valid report from above example request</strong></summary>

Lorem ipsum

```json
{
   "report":{
      "id":"050f3866-607e-4e4f-b701-ab746f6f165e",
      "message":{
         "id":"62ad4157-4094-4394-86e4-251e7d995b3a",
         "threadID":"7badb517-ffc0-46bb-851d-a059b4e2a8c8",
         "author":{
            "uid":"emuster2",
            "displayname":"RXJpa2EgTXVzdGVybWFubg",
            "pronouns":"c2hlL2hlcg"
         },
         "date":1708985767,
         "votes":2,
         "reply":null,
         "content":"UGhhc2VsbHVzIHNpdCBhbWV0IGF1Y3RvciBtaS4gUGVsbGVudGVzcXVlIGV1aXNtb2QgdnVscHV0YXRlIGNvbW1vZG8u",
         "hidden":true
      },
      "author":{
         "uid":"ffulani7",
         "displayname":"RnVsYW4gQWwtRnVsYW5p",
         "pronouns":"YW55IHByb25vdW5z"
      },
      "date":1709687964,
      "reason":[
         "Suspected violation of academic integrity"
      ],
      "comment":"RG9uZWMgdWx0cmljZXMgYXJjdSBhIHRlbGx1cyBmZXJtZW50dW0gcHVsdmluYXIuIEFsaXF1YW0gbW9sZXN0aWUgYSBudW5jIHZpdGFlIHRpbmNpZHVudC4g"
   }
}
```
</details>

## 400 Bad Request

Catch-all return code

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional errors notes |

## 401 Unauthorized

Returned when no token was sent or the token sent was invalid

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

If a student or IA attempts to view a report

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `permission` | `number` | yes | [permission octal](comment-permissions) | Required permission set to perform operation |

### Examples

<details>
<summary><strong>Student or IA makes request for a report</strong></summary>

```json
{
    "permission": 4
}
```
</details>

## 404 Not found

The report with ID `{reportID}` was not found.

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