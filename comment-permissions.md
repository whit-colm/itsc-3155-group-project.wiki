# Permissions Overview

**UNDER CONSTRUCTION**

Octals!

---

All requests made to the server must include an authorization token. For demonstration purposes, this token is assumed already authenticated. The associated user will have the following roles:

- Instructor
- IA
- Student

Users have an **octal** associated with them, a number 0-7 which determines their abilities within the system. The reason is 3 roles can be represented as 3 bits of data.

```
000
││└─ "Student" access
│└── "IA" access
└─── "Instructor" access
```

A user with only student permissions will have permissions in binary `0b001` -> 1 in decimal. A user with the Instructor and Student roles would have permissions `0b101` -> 5 in decimal.

The reason this is done is to make back-end logic worryingly simple. To verify permissions, we can check `if user.perms > 4` or whatever to check if they have instructor perms. If the user does not meet the required perms, we'll send back a 403 with the minimum permission level required.

# NOTES:

- **Authorization != authentication**; authentication is verifying a person is who they say they are (e.g. via a login screen or cryptographic key), whereas authorization is the process of allowing an authenticated user to perform specific actions.
- This is not a production-sound design, however it makes modeling easier. Do not take this away as a good idea.