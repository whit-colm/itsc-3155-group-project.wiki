# Base64 - What it is and when to use it.

base64 is expected in many fields in this API, this is a brief discussion on why.

## What it is

> **Wikipedia** Base64 is a group of [binary-to-text encoding](https://en.wikipedia.org/wiki/Binary-to-text_encoding) schemes that transforms [binary data](https://en.wikipedia.org/wiki/Binary_data) into a sequence of [printable](https://en.wikipedia.org/wiki/Graphic_character) characters, limited to a set of 64 unique characters. More specifically, the source binary data is taken 6 bits at a time, then this group of 6 bits is mapped to one of 64 unique characters.

Or in laymen's terms, Base64 takes any string and encodes it as characters from a specific set. In our case, base64url uses the uppercase and lowercase English letters, the numbers 0-9, and the symbols `-` and `_`. Here we can encode the string `Hello, World!` into `SGVsbG8sIFdvcmxkIQ` which can just as easily be converted riht back out

<details>
<summary>Base64 Character set</summary>

`['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', '0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '-', '_']`

</details>

## Why we use it

We use base64 to transport complicated strings or strings with special characters. A prime instance is message bodies. Consider the following text:

> That's a really great question! One of my go-to quotes regarding this comes from Walter Rodney's *How Europe Underdeveloped Africa*:
> 
> \> "*Occasionally, it is mistakenly held that Europeans enslaved Africans for racist reasons. European planters and miners enslaved Africans for economic reasons, so that their labor power could be exploited. Indeed, it would have been impossible to open up the New World and to use it as a constant generator of wealth, had it not been for African labor.*"

The text has several things that would break JSON: the double quotes, the newline, the commas. Instead, by encoding it in base64, we are guaranteed the fact that it will transport without issue (so long as both sides sanitize their encodes and decodes. This would encode as follows (for readability, line breaks have been added after 76 characters. This would not happen in production):

```
VGhhdCdzIGEgcmVhbGx5IGdyZWF0IHF1ZXN0aW9uISBPbmUgb2YgbXkgZ28tdG8gcXVvdGVzIHJl
Z2FyZGluZyB0aGlzIGNvbWVzIGZyb20gV2FsdGVyIFJvZG5leSdzICpIb3cgRXVyb3BlIFVuZGVy
ZGV2ZWxvcGVkIEFmcmljYSo6Cgo-ICIqT2NjYXNpb25hbGx5LCBpdCBpcyBtaXN0YWtlbmx5IGhl
bGQgdGhhdCBFdXJvcGVhbnMgZW5zbGF2ZWQgQWZyaWNhbnMgZm9yIHJhY2lzdCByZWFzb25zLiBF
dXJvcGVhbiBwbGFudGVycyBhbmQgbWluZXJzIGVuc2xhdmVkIEFmcmljYW5zIGZvciBlY29ub21p
YyByZWFzb25zLCBzbyB0aGF0IHRoZWlyIGxhYm9yIHBvd2VyIGNvdWxkIGJlIGV4cGxvaXRlZC4g
SW5kZWVkLCBpdCB3b3VsZCBoYXZlIGJlZW4gaW1wb3NzaWJsZSB0byBvcGVuIHVwIHRoZSBOZXcg
V29ybGQgYW5kIHRvIHVzZSBpdCBhcyBhIGNvbnN0YW50IGdlbmVyYXRvciBvZiB3ZWFsdGgsIGhh
ZCBpdCBub3QgYmVlbiBmb3IgQWZyaWNhbiBsYWJvci4qIg
```

# When to use it

> NOTE: Fields which expect base64 will have an icon attached: ![B64](https://img.shields.io/badge/B64%20-%20%23d33682?style=flat-square)

The API expects base64 whenever a field has user input and cannot be guaranteed clean. Examples include (but are not limited to):
- Display names (the quote in `"O'Rielly"` may confuse JSON)
- Pronouns (someone might set theirs as `"they, them"`)
- Text bodies (see above)
- Question titles (similar to text bodies)

We do not use it when the system generates information, or when we know the inputs will not have anything funny in them:
- UUIDs
- timestamps
- post tags
- NinerNET IDs