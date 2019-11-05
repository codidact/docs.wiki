Let's make sure we all agree, broadly, on what we're building.  This page is *ideas* for *functional* requirements, not implementation details, and focuses on the minimum viable product (MVP).

*This page was a starting list.  MVP features are being discussed on the [forum](https://forum.exchangestack.exchange/).  Feel free to link them here, but treat the forum as authoritative for now.  When we start reaching consensus on the forum we can update this page.*(


## Questions and answers

- Users will be able to ask and answer basically like on Stack Exchange.
- Questions and answers can use formatted text. Probably CommonMark, which is close enough to SE markdown that importing from SE should mostly work.
- On-site notifications of answers. Email can come later.
- Questions and answers can include images *need to determine storage - i.e., local vs. 3rd-party like imgur*
- [Tags](https://forum.exchangestack.exchange/t/categorizing-questions-with-tags/43/3) *For questions only (like SE) or also for answers?* *What process for creating tags?*
- Some on-hold/reopen mechanism?  (We'll need this at some point, but is it MVP?) *Arguably at least some hold will be needed for the first time (probably day 1!) that a question gets posted that is messed-up-but-not-intentionally-bad/spam*.
- Anybody can edit.  (Are edit reviews part of the MVP?) *Reviews and/or minimum reputation is likely needed to avoid garbage edits and newbie edit wars.*
- [Voting](https://forum.exchangestack.exchange/t/mvp-proposal-quality-control/41) and reputation initially like Stack Exchange, but configurable later. *Some basic reputation factors - e.g., 5 for question, 10 for answer, 15 for accepted answer should to be in place initially. Things like bounties could come later.*
- Some form of flagging/reporting. Even if it doesn't get much use at first, the cases where it's needed can get very bad.

## Users

- [User profiles](https://forum.exchangestack.exchange/t/user-public-profiles-in-mvp/44) link to all of a user's public actions.
- User profiles imported from a Stack Exchange site link back to the SE profile (for convenience but possibly needed for the attribution requirement).
- Some answer for user login.

## Site features

- Each site has some place for discussions *about* the site, whether that's a per-site meta site or something else.
- Some way to leave feedback on posts, whether that's comments, a "talk" page, or something else.
- *Not MVP:* chat.
- Some sort of sockpuppet detection mechanism, available to admins only for MVP (it might start as a collection of `select` statements).

## Integration with Stack Exchange

- A new site can be seeded from a Stack Exchange site in a way that adds the links needed by the license.
- A site can be periodically updated from SE to get new posts and non-conflicting edits.  For MVP: if a post has been edited locally it's ok to just not accept edits from SE any more, instead of trying to merge.  Later we'll want to do something better here.  We probably do *not* want to take deletion events from SE.
- A user can "claim" the corresponding SE user (verification method TBD *probably OAuth will work, but if that is unavailable then maybe require a profile edit to add a specified random code, like Let's Encrypt and some other systems can use DNS TXT records to verify domain control?*) and content, which *should* (check legalities) let us stop maintaining backlinks for that content.

## ...
