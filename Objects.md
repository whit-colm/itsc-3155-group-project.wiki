A list of objects, another doc will be made regarding API endpoints.

# NOTES:

- Types will need to be finalized.

## User

A User is a user

- "ID" (`UUIDv4`) - System internal UUID
- "username" (`string`) - NinerNET ID
- "name" (`string`) - Display name of the user
- "hidden messages" (`["Thread ID"][]Message`) - A map of Thread IDs -> List of blocked messages in the thread.
- profile pic/access token/whatever is "from SAML" (i.e. TODO: what do we do here??)

## Message

- "ID" (`UUIDv4`) - Unique ID of the message
- "ThreadID" (`UUIDv4`) - Unique ID of the thread the message was sent in.
- "Author" (`User`) - The person who made the message
- "Date" (`"Unix Timestamp"`) - Unix timestamp of message publication
- "Votes" (`int`) - The sum of all votes for the post
- "Reply" (`UUIDv4`) - UUID of the message being replied to [see discord replies], default to thread question [in which case do not show message being replied to].
- "Content" (`string`) - The actual content of the message
- "Hidden" (`bool`) - If a message has been "deleted" by an instructor, hiding it from view. Note this does not actually remove the message from the system, nor can it be modified or deleted if true.

**NOTES**:

- If message is hidden, do not send contents by default? how to model in data.

## Thread

- "Question" (`Message`) - The question at the top of the thread; information like thread ID or author should be taken from this `Message`.
- "Anonymous" (`bool`) - If the question is asked "anonymously" [anonymous questions should still be viewable by Professors or TAs].
- "Responses" (`Message[]`) - A list of responses to the question.
- "Community Award" `&Message` - The message given the community award, that is the message with the most votes
- "Author Award" `&Message` - The message given the author award, that is the message which the author chooses as the best answer they were given
- "Instructor Award" `&Message` - The message given the instructor award, that is the message certified as correct by an instructor
- "Tags" (`[]string`) - The tags associated with this post. Tags are pre-defined at a system level and can either be added or not, users cannot set custom tags on posts.

**NOTES:**

- How are tags handled?
  - This is a "good" idea, but implemntation is fuzzy
- How are awards actually handled?

## Vote

When a `Vote` is sent, the "Post"'s vote count should increase by 1.

If another `Vote` is sent with the same post and user (i.e. the voter has already voted on the post), then their vote should be removed.

- "Post" (`UUIDv4`) - The UUID of the post being upvoted
- "Voter" (`UUIDv4`) - The UUID of the person upvoting the post

## Award

An award grants an award as dictated by "Type" to the "Message" in the "Thread" listed by the Message's ThreadID.

A new Award of a given type overwrites the previous award sent.

- ~~"Awarder" (`UUIDv4`) - The UUID of the `User` granting the award~~ necessary? how do we validate API calls?
- "Message" (`UUIDv4`) - The UUID of the `Message` getting the award
- "Type" (`int8`) - The type of award being granted, 0 for community, 1 for author, 2 for instructor

## Reports

A `Report` flags a message as violating academic integrity or acceptable conduct guidelines.

- "ID" (`UUIDv4`) - Unique ID of the report
- "Timestamp" (`int64`) - Unix timestamp of the report's creation
- "Message" (`UUIDv4) - Unique ID of the message being reported
- "Reporter" (`UUIDv4`) - Unique ID of the user sending the report
- "Reason" (`int8`) - Category for the report being made (0 for Academic Integrity, 1 for offensive content, 2 for hateful content, etc.)
- "Comment" (`string`) - Additional comments by the person reporting

Questions:

- What are all reason categories for a report?