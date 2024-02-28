# Two types of request parameters.

There are two types of requests, those which are included in the path (***"path parameters"***) and those which are appended to the URL (***"query parameters"***):

## Path parameters:

Path parameters will be used when the value is required. 

```
https://example.tld/{variable}/
https://example.tld/{variable}/constant/
https://example.tld/{variable1}/{variable2}/

https://reddit.com/r/programming
```

## Query parameters

Query parameters are optional key-value pairs used for quick requests like sorting or pagination.

```
https://example.tld/constant?key=value
https://example.tld/constant?key1=value1&key2=value2

https://www.youtube.com/watch?v=IG2JF0P4GFA
```