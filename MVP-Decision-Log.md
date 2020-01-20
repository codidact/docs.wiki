# We build a Q&A engine to iterate on.

This is not another functional specification.
This just gathers the in/out decisions as well as links to open issues.

_Remark: I gathered decisions regarding features, e.g. what does Codidact do and regarding the tech stack, not smaller stuff (e.g. snake case vs camel case of variables or stuff) even if that was MVP tagged._

_This also does not try to capture the DB schema & setup debates from the forum._

## MVP — What's in

* [Comments exist](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/25?u=helmar)
    * Comments are threaded
* Community Sites
    * [Custom CSS](https://forum.codidact.org/t/customization-of-sites/116/5)
    * [Custom Color Set / Header Images](https://forum.codidact.org/t/customization-of-sites/116/5)
        * Implicit design decision: There are header images
    * [Adaptable Help / FAQ pages](https://forum.codidact.org/t/customization-of-sites/116/5)  
        * Implicit decision: There are Help/FAQ pages in MVP
* [Cookie Usage](https://forum.codidact.org/t/mvp-cookie-policy/196/8)
    * Restrictive and not used for nasty stuff
* [Metas](https://forum.codidact.org/t/mvp-meta-site-concept/129/17)
    * We have meta sites for discussions about the community and the software. They either use a Q&A-based approach or a more discussion-oriented one.
    * We need to have instance-level discussions (network meta) and community-level (per-site meta) discussion sites.
    * The instance-level and the community-level meta discussion forums should be separate for now (contentious point; decision based on like-score)
    * Meta sites should be freely and easily accessible.
* [Post Deletion, Closure](https://forum.codidact.org/t/mvp-proposal-quality-control/41/7)
    * Details of Closure & Deletion unclear
* [Post Voting](https://forum.codidact.org/t/mvp-proposal-quality-control/41/7)
    * Up/Down Voting
    * [Question Voting](https://forum.codidact.org/t/should-questions-have-votes/456/23)
        * Questions contains up and downvotes separately (Assumption on Q-List & Q-Details page)
* [Tags](https://forum.codidact.org/t/categorizing-questions-with-tags/43/6?u=helmar)
    * 1-5 tags per question
    * Tag names are alphanumerics and a few punctuation signs.
    * Anybody with a certain privilege can create a tag.
    * Anybody with a certain privilege can edit tag descriptions.
    * People can browse the list of tags.
* User Privileges
    * [Progress to further privileges displayed on profiles](https://forum.codidact.org/t/mvp-discussion-reputation/99/47?u=helmar)
* [User Profiles](https://forum.codidact.org/t/user-public-profiles-in-mvp/44/21)
    * User name, free text bio/profile
    * Activity Log
    * Associated SE account
    * [Implicit: Contains list of user's questions](https://forum.codidact.org/t/should-questions-have-votes/456/23?u=helmar)
        * Said list of questions contains up and downvotes separately
* [User Notifications exist](https://forum.codidact.org/t/mvp-proposal-requests-for-clarifications-and-feedback/39/25?u=helmar)
    * One trigger: "pinging" in comments

## MVP — What's out — "Not now"

* [Area 51 to launch new sites](https://forum.codidact.org/t/community-creation-in-mvp/115/5?u=helmar)
* Community Sites
    * [Custom JS](https://forum.codidact.org/t/customization-of-sites/116/5)
* [Moderator Elections](https://forum.codidact.org/t/moderator-appointment-election-in-mvp/210/7?u=helmar)
* [No publicized user reputation number](https://forum.codidact.org/t/mvp-discussion-reputation/99/47?u=helmar)
* [Post Voting: Extend mechanism](https://forum.codidact.org/t/proposal-do-quality-voting-with-upvotes-downvotes-and-no-votes/631)
    * Out by conflicting with simpler MVP definition (s.a.)
* [Printable Pages](https://forum.codidact.org/t/mvp-printable-pages/110/6)
    * We don't break it on purpose but there's no focus on it.
* Tags
    * [Tag Wikis.](https://forum.codidact.org/t/categorizing-questions-with-tags/43/6?u=helmar)
* [User Profiles Avatars]((https://forum.codidact.org/t/user-public-profiles-in-mvp/44/21)
    * [By affiliation out: Avatar Picture Host Discussion](https://forum.codidact.org/t/user-avatars-should-be-hosted-on-official-image-server-and-not-hotlink-to-external-services/349)
* Badges
    * [Open badges](https://forum.codidact.org/t/would-it-be-interesting-to-have-open-badges/732?u=cellio)

## Codidact — What's out? — "Not ever"

***


## MVP — Undecided Proposal

* [User Moderation Capabilities](https://forum.codidact.org/t/mvp-proposal-user-interaction-moderation/42/15?u=helmar)
* [Import Functionality](https://forum.codidact.org/t/mvp-data-import/48/19?u=helmar)
    * One-time operation sufficient for MVP
    * Is in Func-Spec without forum decision
    * [What to import](https://forum.codidact.org/t/how-should-we-specify-what-to-import-for-mvp/623)
* [Question Closure Mechanics](https://forum.codidact.org/t/question-closure-in-mvp/106/32?u=helmar)
* User Privileges
    * [Privilege levels](https://forum.codidact.org/t/mvp-proposal-user-trust-and-reward-system/114/78?u=helmar)
        * [Follow Up](https://forum.codidact.org/t/proposed-changes-to-the-trust-level-system/536/35?u=helmar)
        * The linked forum post is now in the [functional spec](https://github.com/codidact/docs/wiki/User-Privileges)
        * However, neither forum does not provide insight into what should be considered MVP
        Furthermore these trust levels bring tons of implicit requirements that are so far not within the MVP.     
* [Post Order](https://forum.codidact.org/t/proposal-votes-scores-and-answer-order/385/19?u=helmar)
    * For each answer we display raw upvotes and downvotes. This makes controversy visible.
    * For each answer we compute a score thus: (upvotes + bonus + N) / (upvotes + downvotes + bonus + 2N). Scores are not directly displayed. Default N is 1 but is configurable per-site.
    * We order answers by score, with newer answers winning ties.
    * For questions older than (default) 6 months, new answers are labeled “new” and given a bonus in the scoring formula for the first (default) 7 days. This allows new answers to have more visibility when there are high-scoring answers present already. The amount of the bonus is TBD. All values are configurable per-site, including turning this feature off.
    * _There's discussion ongoing in the forum after the proposal was posted._   

## MVP — Open (One or the other) — "We need a direction, which do we pick?"
* [Authentication](https://forum.codidact.org/t/user-authentication-methods-in-mvp/46)
    * [Suggestion: ASP.NET Core Identity](https://forum.codidact.org/t/what-kind-of-authorization-framework-library-should-we-use/642)
* [Licensing of Content](https://forum.codidact.org/t/mvp-support-for-multiple-content-licenses/313)
* [URL Schemata](https://forum.codidact.org/t/what-should-be-the-url-pattern-for-communities/650/24)

## MVP — Open (In/Out) — "Do we really need that now?"

* [Breadth of Notifications](https://forum.codidact.org/t/mvp-notifications/146)
    * [Another one](https://forum.codidact.org/t/what-kinds-of-notifications-are-mvp/487)
* [Community Customization beyond CSS/Design](https://forum.codidact.org/t/community-customizations-beyond-design-css/301)
* Community Launch Customizations
    * [Lowered trust levels](https://forum.codidact.org/t/bootstrapping-trust-levels-for-young-communities/534)
* [Computation of Post Scores](https://forum.codidact.org/t/how-should-we-compute-post-scores/306/29)
* [Degree of Mobile & Accessibility support](https://forum.codidact.org/t/design-constraints-in-mvp-mobile-and-accessible/163)
* [Draft Posts](https://forum.codidact.org/t/do-we-want-draft-posts/500)
* [Image Uploading](https://forum.codidact.org/t/mvp-image-uploading/113/6)
* [Localization](https://forum.codidact.org/t/please-bake-in-localization-from-the-beginning/605/31)
    * Current idea: No focus but trying to enable it down the line
* [MathJax](https://forum.codidact.org/t/should-we-have-mathjax-in-mvp/298/15)
* [Meta beyond "there are metas"](https://forum.codidact.org/t/proposal-meta-and-discussion-posts/451/25)
* [Mod Tool Capabilities](https://forum.codidact.org/t/moderator-tools-mvp/235/11)
* [Post Editing Mechanics](https://forum.codidact.org/t/mvp-post-editing/141)
* [(Semantic) Versioning](https://forum.codidact.org/t/use-semantic-versioning-for-our-version-numbers/438/3)
* [SE Score Import](https://forum.codidact.org/t/import-score-from-se/103/22)
* [Rating of questions and askers](https://forum.codidact.org/t/rating-and-moderating-questions-and-askers/145/19)
    * This wants to go beyond up/down for questions
* [Requirements and Mechanics of Downvotes](https://forum.codidact.org/t/requirements-and-costs-of-downvoting/258/27)
* [Unlocking Upvote Privilege](https://forum.codidact.org/t/unlocking-the-upvote-privilege/257)
