# API Endpoints list (APIVersion: `askhole.api.dotfile.sh/v0alpha0`)

A reference for the location of all endpoints, expected requests, and expected responses. Note that a barer token must be included with all requests which will serve as authorization.

> **WARNING**: Request to curl require a domain, we do not have one yet. The askhole URL will be `askhole.example.tld` for demonstration purposes, but be aware this does not link to anything.

# Notes regarding JSON

JSON is a key-value structured data format which is to be used to communicate between client and server. Keys are always strings but values can be one of the below types. 

> **NOTE**: JSON only has a handful of possible data types, which will have to be marshaled and unmarshaled at each end. If you need to transport a complex structure, make sure it can be broken down into these basic types.

- `string`s - all *text*. Note that things like IDs, even if numeric, should be strings as numbers are expected to have maths performed on them.
  - **examples:** `{"name": "john"}`, `{"telephone": "+17045551329"}`, `{"letterGrade": "A"}`
- `number`s - integers *AND* floating points. Note if you are using a language that requires you define the size of variables (e.g. `i32` in Rust or `double` in Java), this does not include any info of the size it'll fit into.
  - **examples:** `{"age": 20}`, {"price": 39.99}`.
- `bool`s - true and false.
  - **examples:** `{"isStudent": false}`, `{"hasAward": true}`
- `null` - Any value can be null. Note: you cannot assume that you're guaranteed to have required fields so take appropriate checks in the event a monster ate your data on the information superhighway.
  - **examples:** `{"middleName": null}`
- Objects - JSON can contain generic JSON objects, defined with the same types listed here. 
  - **example:** *(this is not an implementation of any API object)*
    ```json
    {
        "student": {
            "id": "josmith8",
            "student": true,
            "votes": 7
        },
        "post": {
            "title": "help me with json",
            "date": 1708978299
        }
    }
    ```
- Arrays - JSON can contain an ordered, arbitrarily large list of elements, each element in an array may be of a different type. Arrays do not have keys and are accessed instead via their index value.
  - **example:** *(this is not an implementation of any API object)*
    ```json
    {
        "postIDs": [
            "70074d54-d571-4ece-a060-7dbce090e70d",
            "e7e62c80-1827-4721-b606-0e117cb67ddd",
            "1c6792ea-88b3-4312-ada7-12b897d848b6",
            "622ef7f7-d094-4aa5-9f07-eef11cb45191",
            "7f909333-3141-4f94-893e-6741d399ac5e"
        ]
    }
    ```

When accessing JSON, it uses a path based on keys similar to a file path (think `/home/myuser/Desktop` on Linux, `C:\Users\My Name\Desktop` on Windows, `/Users/myuser/Desktop` on macOS). So when looking at the object example, getting `student.votes` is `7`; in looking at the array example, `postIDs.0` returns `"70074d54-d571-4ece-a060-7dbce090e70d"`.

---

# Endpoints

under construction; see sidebar (NOT PAGES LIST)