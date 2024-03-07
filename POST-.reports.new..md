# POST `/reports/new/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

Report a message for antisocial behavior.

# Request

## URL Parameters

None

## JSON Parameters

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|
| `messageID` | `string` | yes | - | The UUID of the message being reported |
| `reason` | `array` | yes | <code>[]<a href='GET-.objs.reporttags.'>reporttag</a></code> | The reason for the report |
| `comment` | `string` | no | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) Additional details provided by the reporter about their report | 

## Example:

```bash
curl -L -i -X POST 'https://askhole.example.tld/reports/new/' \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json' \
    -H 'Authorization: Bearer <TOKEN>' \
    -d '{"messageID":"62ad4157-4094-4394-86e4-251e7d995b3a","reason":["Suspected violation of academic integrity"],"comment":"RG9uZWMgdWx0cmljZXMgYXJjdSBhIHRlbGx1cyBmZXJtZW50dW0gcHVsdmluYXIuIEFsaXF1YW0gbW9sZXN0aWUgYSBudW5jIHZpdGFlIHRpbmNpZHVudC4g"}'
```

<details>
<summary>Beautified version of above JSON</summary>

```json
{
    "messageID": "62ad4157-4094-4394-86e4-251e7d995b3a",
    "reason": [
        "Suspected violation of academic integrity"
    ],
    "comment": "RG9uZWMgdWx0cmljZXMgYXJjdSBhIHRlbGx1cyBmZXJtZW50dW0gcHVsdmluYXIuIEFsaXF1YW0gbW9sZXN0aWUgYSBudW5jIHZpdGFlIHRpbmNpZHVudC4g"
}
```
</details>

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 

## 200 OK

The report was sent successfully, returns the generated report.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `report` | `object` | yes | [report](json-report) | The newly generated report object |

### Examples

<details>
<summary><strong>A report generated from the above request</strong></summary>

Lorem ipsum

```json
{
    "report": {
        "id": "050f3866-607e-4e4f-b701-ab746f6f165e",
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
        },
        "author": {
            "uid": "ffulani7",
            "displayname": "RnVsYW4gQWwtRnVsYW5p",
            "pronouns": "YW55IHByb25vdW5z"
        },
        "date": 1709687964,
        "reason": [
            "Suspected violation of academic integrity"
        ],
        "comment": "RG9uZWMgdWx0cmljZXMgYXJjdSBhIHRlbGx1cyBmZXJtZW50dW0gcHVsdmluYXIuIEFsaXF1YW0gbW9sZXN0aWUgYSBudW5jIHZpdGFlIHRpbmNpZHVudC4g"
    }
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
<summary><strong>Corrupted or malformed JSON</strong></summary>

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