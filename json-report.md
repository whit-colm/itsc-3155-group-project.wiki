# `report` object

> API Version: `askhole.api.dotfile.sh/v0alpha0`

The `report` is a common object used which encodes information about a report.

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parsable UUID | Unique ID of the report. |
| `message` | `object` | yes | [`message`](json-message) | Message being reported |
| `author` | `object` | yes | [`author`](json-author) | The author of the report. |
| `date` | `number` | yes | - | UNIX timestamp of the message's publication |
| `reason` | `array` | yes | >=1, [report tags](GET-.objs.reporttags.) | Reason type for the report. |
| `comment` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) Additional notes from the reporter as to the reason for the report. |

# Example

<details>
<summary><strong>An example report</strong></summary>

Reports can only be viewed by instructors.

```json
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
```

</details>