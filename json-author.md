# `author` object

> API Version: `askhole.dotfile.sh/v0alpha0`

The `author` is a common object used which encodes information about the author of a [`message`](json-message)

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `uid` | `string` | yes | [User ID](GET-.user._id.) XOR sha256 XOR `HiddenMessageUser` | The user ID of the author, if the question was asked anonymously or was hidden, it may instead be a hash to allow multiple comments from the same anonymous user to be linked to one another without de-anonymizing them. |
| `displayname` | `string` | no | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) Tthe display name of the author. Not sent in the event the user cannot de-anonymize users/view hidden messages respectively. |
| `pronouns` | `string` | no | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The chosen pronouns of the user. Anonymous users will always have they/them pronouns, a hidden message's author will have no pronouns unless it can be shown. |

# Examples

<details>
<summary><strong>Author is not shown as anonymous, their message is not shown as hidden.</strong></summary>

```json
{
    "uid": "josmith8",
    "displayname": "Sm9obiBTbWl0aA==",
    "pronouns": "aGUvaGlt"
}
```


<details>
<summary><strong>A visualization with the base64 has been decoded</strong></summary>

**FOR DEMONSTRATION PURPOSES ONLY. YOU MUST SEND BASE64 WHEN SPECIFIED**

```json
{
    "uid": "josmith8",
    "displayname": "John Smith",
    "pronouns": "he/him"
}
```

</details>

</details>

<details>
<summary><strong>Author is shown as anonymous, their message is not shown as hidden.</strong></summary>

```json
{
    "uid": "sha3-256:156423b16d1663fe52c544bcaef5a9ef3c5bc1e78395fc15342655ba99580486",
    "pronouns": "dGhleS90aGVt"
}
```

</details>

<details>
<summary><strong>Author's message is shown as hidden.</strong></summary>

```json
{
    "uid": "HiddenMessageUser"
}
```

</details>