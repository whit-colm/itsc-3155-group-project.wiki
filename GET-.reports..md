# GET `/reports/`

> API Version: `askhole.api.dotfile.sh/v0alpha0`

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
    -H 'Authorization: Bearer <TOKEN>'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request
- 401 Unauthorized 
- 403 Forbidden

## 200 OK

The request returns 0/`?limit` reports starting at the most recent + `?offset`.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `reports` | `array` | yes | <code>[]<a href='json-report'>report</a></code> | The requested list of reports |

### Examples

<details>
<summary><strong>Offset is 0, request is 3</strong></summary>

While full reports are sent (in contrast to [`/threads/`](GET-.threads.), it probably isn't the wisest idea to display all the provided data in the feed.

```json
{
    "reports": [
        {
            "id": "353753c5-788f-4a7f-aecf-852ccaf829c3",
            "message": {
                "id": "953cc747-99a7-4f12-a137-5a607d89bfbb",
                "threadID": "da0bbfe7-4e14-4687-93f4-ff0a3778dff2",
                "author": {
                    "uid": "josmith8",
                    "displayname": "Sm9obiBTbWl0aA",
                    "pronouns": "aGUvaGlt"
                },
                "date": 1709769559,
                "votes": 1,
                "reply": null,
                "content": "IElkIGxlbyBpbiB2aXRhZSB0dXJwaXMuIEVsZW1lbnR1bSBmYWNpbGlzaXMgbGVvIHZlbCBmcmluZ2lsbGEgZXN0IHVsbGFtY29ycGVyIGVnZXQuIEFsaXF1YW0gc2VtIGZyaW5naWxsYSB1dCBtb3JiaSB0aW5jaWR1bnQgYXVndWUgaW50ZXJkdW0gdmVsaXQu",
                "hidden": false
            },
            "author": {
                "uid": "unowen03",
                "displayname": "VWx5c3NlcyBOYW5jeSBPd2Vu"
            },
            "date": 1709772090,
            "reason": [
                "Hate speech"
            ],
            "comment": "RGlhbSBtYWVjZW5hcyBzZWQgZW5pbSB1dC4"
        },
        {
            "id": "7430638f-90ca-4873-a4de-93c46d48b7a4",
            "message": {
                "id": "26d5da04-273e-4384-b807-759484ec8ed1",
                "threadID": "c529af0a-6e24-48d2-82fa-e2051795af41",
                "author": {
                    "uid": "meiwang1",
                    "displayname": "TWVpbGkgV2FuZyAo546L576O5Li9KQ",
                    "pronouns": "emllL2hpcg"
                },
                "date": 1708982509,
                "votes": 0,
                "reply": null,
                "content": "RG9uZWMgc2NlbGVyaXNxdWUgYW50ZSBhdCBtb2xlc3RpZSBtb2xlc3RpZS4gUHJvaW4gdWx0cmljZXMgZWdldA",
                "hidden": false
            },
            "author": {
                "uid": "amsharma9",
                "displayname": "QW1hbiBTaGFybWE",
                "pronouns": "aXQvaXRz"
            },
            "date": 1709770560,
            "reason": [
                "Offensive or inappropriate behavior",
                "Something else"
            ],
            "comment": "RWxlaWZlbmQgZG9uZWMgcHJldGl1bSB2dWxwdXRhdGUgc2FwaWVuIG5lYyBzYWdpdHRpcyBhbGlxdWFtIG1hbGVzdWFkYS4gRnJpbmdpbGxhIHBoYXNlbGx1cyBmYXVjaWJ1cyBzY2VsZXJpc3F1ZSBlbGVpZmVuZCBkb25lYyBwcmV0aXVtIHZ1bHB1dGF0ZSBzYXBpZW4gbmVjLg"
        },
        {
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
    ]
}
```
</details>

## 400 Bad Request

Catch-all return code.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `message` | `string` | no | - | Additional error notes |

## 401 Unauthorized

Sent when no token was sent or the token sent was invalid.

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

Only instructors may see reports, IAs and Students will receive a 403.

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