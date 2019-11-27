_Draft in progress._

## Overview

Codidact is a web-based Q&A platform with similarities to Stack Exchange.  A Codidact instance (a "network") hosts one or more communities (or "sites").  A community has a topic area, which might be broader (like programming) or narrower (like chess).  Decisions about community content and governance will be resolved separately; the functional spec focuses on platform capabilities.

A community has the following kinds of content:
- Questions, which must have one or more tags (which link to tag descriptions).
- Answers, which are attached to (and responses to) questions.  Answers are sorted based on votes to place the most-supported answers at the top.
- Feedback, which can be attached to questions or answers.
- Tag descriptions, one per tag, containing a short summary and an optional longer description.
- User profiles, which provide access to all of a user's activity in that community and may contain personalization.  A user's questions, answers, and feedback link to the user profile.
- Question lists, to enable browsing and seeing updates.  As with Stack Exchange, a user visiting the site sees a reverse-chronological list of questions with recent activity. Other sorting options are planned.
- A place for meta discussion.

To participate, a user must have and log into an account.  Core user actions include asking questions, answering questions, providing feedback, voting, and editing questions, answers, and tag descriptions.  Some actions are restricted until a user earns corresponding privileges.  Privileges are earned through community activity.

Communities have moderators, who can act on any community content including deleting material.  All deletions are soft, both to allow undeletion and for auditing.  Moderators are able to respond to flags on content raised by users.  Moderators can temporarily restrict a user's specific privileges (for example, removing the ability to provide feedback for a day).  Moderators do not (at this time) have access to PII.

A Codidact instance has administrators, who have access to PII when needed and can take actions that moderators cannot take (such as investigating sockpuppets).

Subsections (or sub-pages, as needed) will develop these functional areas in more detail.
