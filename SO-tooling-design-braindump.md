### Stakeholders
 * Stack Overflow (SO) monitor, assigned to individuals on a weekly basis. Assures that portfolio related questions get addressed.
 * Stack Overflow "data scientist". Analyzes Stack overflow activity related to our portfolio to identify growth opportunities.

### Hills

* A SO monitor can access a dashboard that displays SO questions.

* A SO monitor can quickly identify questions in the dashboard that require attention, such as a response or a follow-up activity. A follow-up activity might result in collateral or another deliverable that would empower other service users to achieve similar goals (as stated in the SO question) without intervention from an IBM employee.

  * ... can apply filter(s) to show/hide questions associated with certain _tags_ (e.g. `cloudant`)
  * ... can apply filter(s) to show/hide questions that have _no accepted answer_
  * ... can apply filter(s) to show/hide questions that have _no answer_ 
  * ... can manipulate the sort order of questions (default: by date descending => newest questions first)
  * ... can reset filter conditions and sort order to their defaults (which should reflect the most commonly used presentation format, e.g. "display questions with no accepted answers for all registered tags sorted by date in descending order"
  * ... doesn't have to re-apply customized display settings each time the SO page is visited

* A SO monitor can navigate to SO for any displayed question from the dashboard using a single click

* A SO monitor can see for each displayed question summary statistics in the dashboard, such as _tags_, _has accepted accepted answer_, _# answers_ or _fup required_

* A SO monitor can share/annotate SO metadata to facilitate the monitoring and analysis processes. 
 * ... can mark a question answered if an answer was provided but not accepted (and the answer appears to be valid)
 * ... can tag a question for follow-up and enter a comment
 * ... can assign a question to various internal categories (e.g. performance, API, programming language, ...)

* A SO monitor can register to receive notifications whenever a new SO question was posted. (similar to RSS notifications in Slack)

* A SO data scientist can access a dashboard providing summary information for each monitored tag (e.g. there are 55 open Cloudant questions).

* A SO data scientist can load raw data using an API (e.g. into a jupyter notebook) to run custom analysis


-------

Some Notes (This is Glynn here, by the way)

## Authentication

We need to know who's doing what. I suggest we take an nps/advocated approach i.e. a user types "/so" in Slack and gets a link which logs them in to our web-based system (for a long time). 

We also need to know which StackOverflow user this person is. Perhaps on first login, the user is prompted for their StackOverflow "id' and then we pair the Slack user with the StackOverflow user in our user model.

## Workflow - SO Duty

If I'm an SO Monitor, for each new SO question that I am responsible for triaging I should be able to mark it as either:

- for follow up i.e. we should be answering this question
- not for follow up i.e. this may a perfectly good question but we're not going to answer this one for whatever reason. We can't expect to answer all the questions all of the time

with one click/keypress.

If I'm an SO Monitor, I should be able to see a list of all the "for follow up" questions and be able to assign them to one of our team who would be responsible for answering the question.

## Workflow - SO Answering

If I'm a member of the DevAdv team, I may be assigned an SO question from time to time by the person on SO Duty. I should get a notification (Slack/Email etc) when a question is newly assigned to me. I should be able to view a report that lists all the tickets assigned to me. I should be able to reassign the question to someone else if I can't answer it. I should be able to dismiss the item it is answered by a member of the public

--------------
