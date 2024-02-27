# GET `/objs/tags/`

> API Version: `askhole.dotfile.sh/v0alpha0`

Get a list of all post tags used by the server. Tags should be viewable by everyone, and will return the same values regardless of authorization.

# Request

| **Property** | **Type** | **Required** | **Default** | **Description** |
|:--:|:--:|--:|:--|:--|

## Example:

```bash
curl -L -i -X GET 'https://askhole.example.tld/objs/tags/' \
    -H 'Accept: application/json'
```

# Responses

Type: `application/json`

- 200 OK
- 400 Bad Request

### 200 OK

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `tags` | `[]string` | yes | - | A list of all defined tags. |

### Examples
<details>
<summary>Example</summary>

```json
{
    "tags": [
        "ITSC-1211",
        "ITSC-1212",
        "ITSC-2214",
        "Java",
        "Python"
    ]
}
```
</details>