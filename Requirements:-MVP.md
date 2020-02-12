Use this page to record requirements we have agreed on for the MVP.  Use the [forum](https://forum.codidact.org/) for discussions.

There are some [seed ideas for functional requirements](https://github.com/codidact/docs/wiki/Seeds-for-MVP-Functional-Requirements).

## Functional Requirements

Posts:
- We will have some form of up/down voting on posts. ([source](https://forum.codidact.org/t/mvp-proposal-quality-control/41/6))
- We will allow posts to be closed and deleted; details of closure TBD. ([source](https://forum.codidact.org/t/mvp-proposal-quality-control/41/6))
- We should develop and maintain an editing culture. ([source](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/24))
- We will support CommonMark. ([source](https://forum.codidact.org/t/question-answer-markup-and-editor/69/4?u=cellio))
- We will support image uploading. ([source](https://forum.codidact.org/t/mvp-image-uploading/113/15?u=cellio))

Tags ([source](https://forum.codidact.org/t/categorizing-questions-with-tags/43/6?u=cellio)):
- Each question has 1–5 tags.
- Tag names are alphanumerics and a few punctuation signs.
- Each tag has an optional text description. (Wiki is not required for MVP but nice to have.)
- Anybody with a certain privilege can create a tag.
- Anybody with a certain privilege can edit tag descriptions.
- People can browse the list of tags.

Comments:
- Comments should exist, but with low visibility. ([source](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/24))
- It should be possible to ping a user (or even better: a few users) from a comment. This will result in a notification. ([source](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/24))
- Comments are threaded. ([source](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/24))

Moderation:
- Flagging of posts and comments. ([source](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/24))

Reputation and privileges ([source](https://forum.codidact.org/t/mvp-discussion-reputation/99/41?u=cellio) ad loc):
- We do not display a single user reputation number even if we compute one under the hood.
- We do display whatever “stats” we’re tracking for privileges on the user profile page.
- User can see their progress toward a particular privilege on the help page for that privilege.
- (more about privileges TBD in other threads)

User profile:
- Contains the following elements ([source](https://forum.codidact.org/t/user-public-profiles-in-mvp/44/21?u=cellio))
  - Username
  - Free-form profile text
  - Own activity log
  - Optional associated Stack Exchange account
- Nice to have but not MVP: avatar

On-site notifications ([source](https://forum.codidact.org/t/what-kinds-of-notifications-are-mvp/487/5?u=cellio)):
- new answer to your question
- anything that @-addresses you (comment pings)
- edit to your post
- suggested edit to your post
- your question is closed or reopened
- gained trust level (includes welcome message for new users at TL0)
- message from moderators
- new comment on your post (see post-MVP refinement)
- voting activity on your post (could be aggregated) (see linked post for more about this)

Interface:
- Support for localization, meaning a place to hook it in.  MVP does not require actually localizing anything non-English, just that there be a path. ([source](https://discordapp.com/channels/634104110131445811/644016067441721344/644364650326130699))
- Search: ([source](https://forum.codidact.org/t/on-site-search-including-metadata/60/7?u=cellio))
  - Text-only on-site search.
  - Show and search all questions within a tag.

Customization of site design ([source](https://forum.codidact.org/t/customization-of-sites/116/6?u=cellio)):
- Sites are able to change their color set and header images.
- Sites can customize CSS.

Legal:
- We will handle legal requests manually to begin with. ([source](https://forum.codidact.org/t/mvp-legal-issues-gdpr-copyright-and-trademarks/53/3?u=cellio))
- We must have legal policies in place in MVP, to include information on GDPR, DMCA, and contact details for legal requests. ([source](https://forum.codidact.org/t/mvp-legal-issues-gdpr-copyright-and-trademarks/53/3?u=cellio))
- We must have a way to indicate the license of an individual post if different from the site default. ([source](https://forum.codidact.org/t/mvp-support-for-multiple-content-licenses/313/7?u=cellio); this is for imported content not content created directly on a Codidact site)

## Stack
See: [[Technology-Stack]]

## Community building

There will not be a formal community creation process in MVP. We will start with existing Stack Exchange communities for now. ([source](https://forum.codidact.org/t/community-creation-in-mvp/115/5?u=luap42))

## Introducing new people

We will gently introduce new people into our community and teach them using the software and asking/answering. There'll be inline and in-time help and "wizards" rather than walls of text. We'll invite users to edit posts to fix spelling and grammar in other people's posts.


## Meta discussion communities ([source](https://forum.codidact.org/t/mvp-meta-site-concept/129/17?u=luap42))

- We have meta sites for discussions about the community and the software. They either use a Q&A-based approach or a more discussion-oriented one.
- We need to have instance-level discussions (network meta) and community-level (per-site meta) discussion sites.
- The instance-level and the community-level meta discussion forums should be separate for now (*contentious point; decision based on like-score*)
- Meta sites should be freely and easily accessible.