*Work in progress.*

User stories describe user goals (what is the user trying to accomplish?) and the steps taken to do it through the lens of examples or stories.  These stories are based on the [MVP functional spec](https://github.com/codidact/docs/wiki/Functional-Specification).  In some places there are notes for post-MVP expansions, but that's not the focus here.

## Goal: Browse questions (I'm new here)

1. First-time visitor arrives at the default page for a community and sees the "main site" question list.  The "questions" tab is highlighted.  There is also a tab labeled "meta".  The question list shows question titles, up/down votes, tags, timestamps, and user info.  (Our newcomer probably doesn't much care about who the user are at this point.)  **Not MVP:** Our first-time user sees some introductory help/tour/something (dismissible).

2. The title of question #2 catches user's eye -- "hey, I've always wondered that too!".  User might notice that it's +7 / -1 and has no answers yet.  User clicks on the title, which is visibly a hyperlink.

3. User is taken to the page for that question and now sees the title (again), the body (new), tags (again), vote buttons and counts, and some other links.  User's attention is on the four-paragraph question about an obscure plot point in *Babylon 5*.

4. Branch:

 A. User says "yeah, good question, I dunno either", maybe tries clicking on the upvote button, and hits the browser "back" button. 

 B. User says "ooh, I want to say something about that".  Under the question is a button that says "log in or create account to answer".  User clicks it.

  - This is a new user, so there's no account.  User clicks "create account", enters a display name and password, and clicks the "create" button.  User is returned to the question page, now logged in.
  - The question page now shows an answer textbox rather than the "log in" button.
  - User clicks into the textbox to start typing.  **Not MVP:** The system pops up a message just outside the textbox with helpful tips for answering (because this is someone's first answer).
  - **Not MVP:** User types one sentence and clicks "post".  The system pops up a message about answer length and offers suggestions (explain reasoning, sources, etc).
  - User types an answer and clicks "post".  Page displays the new answer, with voting buttons and the standard links.
  - User clicks the browse back button and returns to the question list (or clicks something obvious in the page header).
  - **Note:** I skipped the comment path here.

5. User clicks on another interesting question.  This one has answers.  

  - User reads question, reads first answer, says "no that's wrong", clicks on the downvote button.  (*We need to figure out what feedback we're giving to people with insufficient trust level to vote.*)  
  - User reads next answer, doesn't know if it's right, sees "view 17 comments" under answer, clicks.  17 comments in 4 threads plus 3 other top-level ones are displayed.
  - User reads some or all comments and proceeds to the third answer.  This one is +5 / -7 and says "view 52 comments".  MVP: no different from previous case.  **Not MVP:** (maybe) partial expansion is shown, just top-level comments and "N children" with each.  Top-level comments have an "expand" control.
  - User eventually returns to main page.

6. User notices that tags are clickable, clicks on the "babylon-5" tag on that one question, and sees a page full of questions with that tag.  User visits individual questions as before.

**Summary:** The main page's question list is the center of our new user's world.  In the process of browsing questions the user tries some operations that aren't available (we need feedback for those) and encounters one "you must log in to do this" barrier and crosses it.  Overall site structure is probably not yet very clear.  The user has likely ignored some tabs at the top of the page, both categories and links for tags, all users, etc.  The question list and its questions are what draw the eye.

