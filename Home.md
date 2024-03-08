# AskHole - A Crowdsourced Instant Tutoring Platform

> API Version: `askhole.api.dotfile.sh/v0alpha0`

These API docs are intended as a definitive reference for servers and clients. A correct implementation of this API (i.e. how it receives, parses, and sends data) allows for communication between both halves without either party having to worry about the others' technical stack.

# API Reference

## Notes

<details>
<summary>Certain notes useful to understanding concepts</summary>

- [JSON Syntax and Types](comment-json-notes)
- [Base64 - what it is and when to use it](comment-base64-discussion)
- [Two types of request parameters](comment-request-parameters)
- [Permissions overview](comment-permissions)

</details>

## Objects

'Objects' is a general term for any standardized data structure not intended for direct consumption by the end user.

### Common Objects

<details><summary>Common objects do not have a definitive endpoint, but are nevertheless vital and used throughout the documentation.</summary>

- [author](json-author) 
  - An author contains the minimum information about the creator of a post or report; their name, pronouns, and user ID. 
  - The value of this changes depending on if their attached post is hidden or viewed as anonymous.
- [message](json-message) 
  - A message is almost like the fundamental particle of this platform.
  - Any user content that isn't a report is a message, and reports have to include a message.
- [report](json-report) 
  - A report is used to flag harmful messages (e.g. violations of academic integrity, hate speech, and general inappropriate online conduct)
  - Any user can create a report, but only Instructors are allowed to view them or take action against the associated messages.

</details>

### Object Endpoints

<details>
<summary>Objects with endpoints are not intended to be directly consumed by the average user. Instead, they are used in conjunction with general views (e.g. getting a list of tags when creating a post)</summary>

#### Profiles

A profile is a volley of information associated with the user. Currently not of immediate use, it is included in being helpful for caching in the first few moments after "log-in"

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/profile/`](GET-.objs.profile.)

#### Tags

Tags are attached to threads; which help categorize them by class, language, or technology. Tags are system-wide and predefined, and can be configured by instructors.

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/tags/`](GET-.objs.tags.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/objs/tags/new/`](POST-.objs.tags.new.)
- [![DELETE](https://img.shields.io/badge/DELETE%20-%20%23F93E3E?style=flat-square) `/objs/tags/{tag}/`](DELETE-.objs.tags._tag.)

#### Report Causes

Report causes operate similarly to tags, however as of now they are hard-coded into the system and cannot be modified. Report causes are attached to reports and define the reason for the report. In a complete system, this would also allow an enhanced moderation suite to direct reports to appropriate groups (e.g. a report of suicidal ideation being directed to a view specifically for institution mental health professionals) 

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/objs/reporttags/`](GET-.objs.reporttags.)

</details>

## User Endpoints

<details>
<summary>User endpoints provide utility which the standard user will likely require.</summary>

### Reports

> See the report common object for more info

`/report[s]?/` are used to view and manage message reports. With the exception of POSTing to /reports/new/, which is open to all users, all endpoints are intended only for use by Instructors.

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/reports/`](GET-.reports.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/reports/new/`](POST-.reports.new.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/report/{reportID}/`](GET-.report._reportID.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/report/{reportID}/hide/`](GET-.report._reportID.hide)

### Threads

Threads are the main container for conversations on the platform. A thread has a question at the top (which is just a message), which can be posted "anonymously", and other users will post responses to (which are also messages). Responses can reply to other responses (think replying in a messaging app like Signal, WhatsApp, or Discord). Responses can be reported for misconduct, hidden from view by an instructor, voted on by the community for correctness, and 3 awards can be granted to responses in a given thread.

<details><summary>More information on threads and messages</summary>

- **Send as Anonymous** - When a question is asked as anonymous, students and IAs will see ~"anonymous user asked...", but Instructors de-anonymize users by default and will see ~"John Smith as anonymous asked..." (exact wordage may change).
  - Questions asked anonymously will still have the author recorded, just not displayed to (most) others.
  - The OP of a question asked anonymously will appear as anonymous in all future messages in the thread.
  - Only the original poster of a question is anonymous. Other replies cannot be made anonymously.
- **Hidden messages** - When a message gets reported, instructors have the option to hide it from view, its content unable to be read by students.
  - Hidden messages will be sent to requests by students without information of their votes, author, or content. However IAs and Instructors will still be sent the message content
    - An example of how this could be shown to the user is a message item with only "This message has been hidden"
    - It would be pertinent to have a clickable "show" button for hidden messages displayed to IAs and Instructors. Something like the html `<details>` tag would be a good idea?
  - Hidden messages will be unable to receive awards or replied to.
    - If a response replies to a message, then the message is hidden, the reply will not be altered. It is new replies to already hidden messages which will be impossible.
    - If a response receives an award before being hidden, that award will be removed.
  - Hidden messages cannot be voted on.
- **Votes** - Any user can give a vote to a message. There are no limits on how many messages a user can vote on, however each message can only receive a single vote from a given user.
- **Awards** - The three awards that can be granted are (in descending order of importance) the *Instructor Award*, *Author Award*, and *Community Award*. Each award can only be given to one message, but one message can receive multiple awards. In the event the thread's author is also an IA/Instructor, the award they will give will be the author award, not the Instructor award.
  - Instructor award: Given by an instructor to the best response; can be their own.
  - Author award: Given by the author of the thread to the response which they feel worked best for them.
  - Community award: Issued by the system automatically ~4 hours after the creation of the thread to the response with the most votes (minimum 3). 
    - The system will re-check every 4 hours for the message in the thread with the most votes, and re-issue the award if said message's vote count is *strictly greater* than the incumbent award holder.

</details>

- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/threads/`](GET-.threads.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/threads/new/`](POST-.threads.new.)
- [![GET](https://img.shields.io/badge/GET%20%20-%20%2361AFFE?style=flat-square) `/thread/{threadID}/`](GET-.thread._id.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/award/`](POST-.thread._threadID.award.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/new/`](POST-.thread._threadID.new.)
- [![POST](https://img.shields.io/badge/POST%20%20-%20%2349CC90?style=flat-square) `/thread/{threadID}/{msgID}/vote/`](POST-.thread._threadID._msgID.vote.)

</details>