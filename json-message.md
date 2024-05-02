# `message` object

> API Version: `askhole.api.dotfile.sh/v0alpha1`

The `message` is a common object used which encodes information about a message (i.e. the questions and answers on a thread)

| **Property** | **Type** | **Required** | **Possible Values** | **Description** |
|:--:|:--|--:|:--|:--|
| `id` | `string` | yes | Parsable UUID | The unique ID of the message. |
| `threadID` | `string` | yes | Parsable UUID | The unique ID of the thread the message is posted in. |
| `author` | `object` | yes | [`author`](json-author) | The author of the message |
| `date` | `number` | yes | - | The UNIX timestamp of the message's publication |
| `votes` | `number` | no | `>= 0` | Number of votes on the post. Questions do not get voted on and will always return null. |
| `reply` | `string` | no | Parsable UUID | The unique ID of the message being replied to. Expect the reply to almost always be in the same thread. If the original message has been deleted (not hidden), it will have a special UUID of all zeroes. |
| `body` | `string` | yes | - | ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square) The text of the message comment. Will be empty string if message is hidden. |
| `hidden` | `boolean` | yes | - | If the message has been hidden due to potential violations of conduct. If set, then a message's body, author, and votes fields will be default values for all users other than the OP of the hidden message, IAs, Instructors, and Administrators. |
| `question` | `boolean` | yes | - | If the message is marked as a the question for the thread. Only **one** message should have this bit set per thread. |

# Examples

<details>
<summary><strong>Message is not question, is not shown as anonymous, and is not shown as hidden</strong></summary>

Note that the only difference between a message not being shown as hidden (i.e. a hidden message viewed by the message's author, an IA, Instructor, or Administrator) and not being hidden at all is the value of `hidden`.

```json
{
  "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
  "author": {
    "uid": "emuster2",
    "displayname": "Erika Mustermann",
    "pronouns": "she/her"
  },
  "date": 1708985767,
  "votes": 2,
  "reply": null,
  "body": "Phasellus sit amet auctor mi. Pellentesque euismod vulputate commodo.",
  "hidden": true
}
```

<details>

<summary>An example message which is not shown as hidden and is not marked as hidden.</summary>

```json
{
  "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
  "author": {
    "uid": "emuster2",
    "displayname": "Erika Mustermann",
    "pronouns": "she/her"
  },
  "date": 1708985767,
  "votes": 2,
  "reply": null,
  "body": "Phasellus sit amet auctor mi. Pellentesque euismod vulputate commodo.",
  "hidden": false
}
```

</details>
</details>

<details>
<summary><strong>Message is question, is not shown as anonymous, and is not shown as hidden</strong></summary>

Here the only differences are:

- `id` and `threadID` have the same values.
- `votes` is null.

```json
{
  "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "threadID": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "author": {
    "uid": "emuster2",
    "displayname": "Erika Mustermann",
    "pronouns": "she/her"
  },
  "date": 1708985767,
  "votes": null,
  "reply": null,
  "body": "Phasellus sit amet auctor mi. Pellentesque euismod vulputate commodo.",
  "hidden": true
}
```

</details>

<details>
<summary><strong>Message is not question, is shown as anonymous, and is not shown as hidden</strong></summary>

Only the author of the thread can be shown as anonymous, and will always be so in any of their replies in their thread.

The example hash is simply the sha3-256 of the user's ID (`emuster2`), however in production the hash should also be salted to prevent rainbow tables.

> The reason a hash is used is to make sure the OP can be tracked, so if two messages both have the same sha256, it is safe to display them as the same person, even if the actual user is not de-anonymized.

```json
{
  "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
  "author": {
    "uid": "sha3-256:38e7e2882df68eff57455263b35f3340a38a22f6e891772b019e5653eb969907",
    "pronouns": "they/them"
  },
  "date": 1708985767,
  "votes": 2,
  "reply": null,
  "body": "Phasellus sit amet auctor mi. Pellentesque euismod vulputate commodo.",
  "hidden": true
}
```

</details>

<details>
<summary><strong>Message is not question, is not shown as anonymous, and is shown as hidden</strong></summary>

The `author.uid` is the reserved value `HiddenMessageUser`, the `votes` are null, and the `body` is the empty string.

```json
{
  "id": "62ad4157-4094-4394-86e4-251e7d995b3a",
  "threadID": "7badb517-ffc0-46bb-851d-a059b4e2a8c8",
  "author": {
    "uid": "HiddenMessageUser"
  },
  "date": 1708985767,
  "votes": null,
  "reply": null,
  "body": "",
  "hidden": true
}
```

</details>