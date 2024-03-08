# Notes

- [JSON Syntax and Types](comment-json-notes)
- [Base64 - what it is and when to use it](comment-base64-discussion)
- [Two types of request parameters](comment-request-parameters)
- [Permissions overview](comment-permissions)

# Objects

## Common Objects

- [author](json-author)
- [message](json-message)
- [report](json-report)

## Object Endpoints

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/profile/`](GET-.objs.profile.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/tags/`](GET-.objs.tags.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/objs/tags/new/`](POST-.objs.tags.new.)
- [![DELETE](https://img.shields.io/badge/DELETE%20-%20%23F93E3E?style=flat-square) `/objs/tags/{tag}/`](DELETE-.objs.tags._tag.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/reporttags/`](GET-.objs.reporttags.)

# [User Endpoints](Endpoints)

## Reports

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/reports/`](GET-.reports.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/reports/new/`](POST-.reports.new.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/report/{reportID}/`](GET-.report._reportID.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/report/{reportID}/hide/`](POST-.report._reportID.hide.)

## Threads

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/threads/`](GET-.threads.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/threads/new/`](POST-.threads.new.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/thread/{threadID}/`](GET-.thread._id.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/award/`](POST-.thread._threadID.award.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/new/`](POST-.thread._threadID.new.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/{msgID}/vote/`](POST-.thread._threadID._msgID.vote.)