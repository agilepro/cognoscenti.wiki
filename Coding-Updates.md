# September 2017

* Meeting Timers!   When the meeting is in Run mode, entries appear on each agenda item to start a timer.  When running the timer shows elapsed time for that agenda item, as well as remaining time according to the original estimate.   It shows yellow if you have time, and red if you exceed the planned time.   You can start any agenda item any number of times ... the the continues to accumulate.  Only one agenda item accumulates at a time, so starting one stops whatever other timer was running.  There is a total for the meeting AND there is a stop button to stop whatever timer is running.   Starting and stopping timers is a command to the server, so the timers is in some sense actually started on the server, and everyone viewing will see the same times (when they refresh).  If the page that started the timer is closed suddenly, there is no effect on the timer.  All pages update the time every second, but this is just a display function.  The time accumulates whether a page is updating or not.

# August 2017

* Redesigned ALL pop up dialogs to have tabs at the top.  Many have only a single tab, and that is the title of the dialog box.  But dialogs that have two or three panels have a tab for each.  MUST more visually clear what is going on, and the light purple fits well with overall color theme.
* Each person can designate their own timezone.  Addressed the problem saving profile settings
* All dates and times in email are put into the message in the timezone of the person being addressed.
* Email subjects can contain template variables.  This allows dates in the subject to be in the timezone of the person being addressed
* Timezone ID (e.g. America/Los_Angeles) can be displayed to indicate timezone, instead of GMT-0700 format
* Meetings have a timezone display that lists the time in each of the timezones.  Seven common timezones are included by default, but this is extended by the timezone selection of the individual members.
* Meeting minutes are generated in the timezone of the owner of the meeting, (so meetings in Europe will show European time instead of California time) and times are formatted properly.
* traffic-light indicators are called "R-Y-G" for Red-Yellow-Green and expanded all the tool tips to make this clear.
* Some performance improvement, cache defeaters are reliably disabled in production environment, and meetings load data asynchronously.
* instruction text everywhere is green now, because people felt the light blue looked too much disabled.  
* Action item: There is a clear box around the status area to make it more inviting to click on.  Blue highlight appears on rows that are clickable.  New option menu to get you back to the list of activity.  Status list view is now the default view for list of action items.

# July 2017

* Eliminated document public/member only distinction.  All documents are member only now.  If you want to make a document public use a Share Port
* Tons of small changes in response to the usability testing.  Improved tool tips.  Better guidance.  Elimination of arbitrary differences that are confusing.

# May 2017

* Introduced Share Ports to give others controlled access to documents without forcing them to log in.  This is a better paradigm easier to understand and easier to control than the "public" setting on documents.  

# April 2017

* Meetings have a draft mode. Always started in draft. Email about the meeting is never sent until switched to planning mode.
* When creating a meeting, you have access to and can set the notification time (minutes before meeting start time)
* All comment types (comment, round, proposal, minutes) have the ability to suppress email for that comment. Nobody will get email when that email sending is switched to suppress.
* The pop up dialog now has two panels, one for writing, and the other for all the rest of the junk like suppressing email, and comment type. Some significant UI improvements in how attachments are displayed.
* Fixed some autosave bugs that were not saving when you change things other than the text of a comment.
* All comment types can be used to create a decision at any time. (Not just proposals)
* All kinds of comments can be deleted.
* You can access copies of all the email that was sent to you. Go to the "Workspace Personal" page and new button in top right corner takes you to email filtered by your address. You can then see the email by clicking on a row. You can change the filter and see all email. Just for that workspace. You can also access this from the admin page.
* Hyperlinks are underlined everywhere to make it obvious they are hyperlinks
* I finally found the right combination of HTML positioning incantations to make the options button stay in the upper right corner properly.
* In some cases email messages would have links in the body that were not full links, and would not work from email. That is fixed.
* Added tool tip messages to several dozen places in the UI.
* Timezone indicators appear in a few more places

# February 2017

* New global list of all sites for administrator
* Ability for administrator to add themself to the owners for a give site, so that the site can be administered.

# November 2016

* New Date-Time-Picker. You select the day, that then displays all the hours of the day. You pick an hour, and that shows 0:00, 0:15, 0:30, and 0:45. There is no more pull-down list for the hour and minutes. You can see this currently in the "Clone a Meeting" page and in the "Meeting Settings" box. I hope to move this to be used everywhere you select a date, such as deadlines. 

* Most significant change is in the Roles page.
** The list of users is "cleaned up" and duplicate entries removed. The duplicates were causing all the problems that John was having adding people to the Weaver Training workspace. You should have no problem.
** Role edit is a pop-up which takes the entire width, so it does not squish the buttons down off the screen
** Role details are listed on the main list, which is also full width.
** Click on the icons to visit the profile and invite. This feels a lot better to me because you don't have to "edit" the role just to invite them.
* Comments have an "also notify" where you can enter a list of people who will receive email notifications regardless of whether they are subscribed to the topic or not. This WILL subscribe them to the topic. Forrist was asking how to do this, so now you have a way. I would like eventually to make this happen by typing @username in the editor, but that is a lot more work.
* Appearance: the boxes around entry fields disappeared with the 'material' look. I have undone a couple of the 'material' changes so that boxes around entry fields are recovered, and they glow blue when focus is set. These are "bootstrap" standards which I think are quite well designed. This helps ALL entry boxes across the product.
* Session won't time out any more. There is a 'keep-alive' ping which will keep your session alive as long as the page is open. This should eliminate a whole host of problems. Last meeting Forrist ran into a bunch of problems which I traced back to being logged out at the wrong time, causing very confusing error messages.
* Spell checker is working. There was an option that had to be turned on.
* Site user management. Improved the ability for site administrators to search and correct user settings. You can get a list of all the user email addresses in the site, along with what workspaces they are in. I sent out a link to a video explaining how to use this today.
* Action item editor clean up.



# October 2016
* Ability to Mute Email - yes, we have been talking about this a long time. Currently all members get an email when a topic is created. There is now a new option on the 'personal' page of a workspace that allows you to Mute Email notifications. Ifyou check this box, you will NOT receive email about new topic being created in that workspace.
* Comment Subscriptions - Most of the email today comes from comments (including rounds and proposals) Discussion topics now have subscribers. The creator of the topic is the first subscriber. If anyone created a comment, or update the topic in any way, they will be added to the subscribers list. Email for comments will ONLY go to the subscribers. You can manually subscribe and unsubscribe.

* New Colors and Styles in the UI - This represents a large effort by Sven to update the colors and to move to the "Material" style which Google is trending now.  The navigation bar is now on the left. The breadcrumbs is significantly nicer, adn the titles of the page are a larger font below the breadcrumbs, not following it. Many of the panels has a three-d look with a small shadow around them.
 
* Minutes generated from a meeting will now include all comments, all proposals, and all rounds, including the responses. Before you ONLY got the minutes (on the theory that random comments would be unwanted). Instead, from what I have seen isthat rounds and proposal definitely should be part of the minutes, and people use comments when they should use minutes, and usually the comments are desired to be in the minutes. So -- you still can edit and take them out if you don't want them.
* Email for rounds and proposals is improved slightly. The final concluding email will include everyone's responses directly in the email.
* I may finally have fixed the problem where URL links fail in email sometimes.
* Cloning a meeting allows you to set the description of hte new meeting at the time you clone, as well as the time delay for sending the reminder.
* Meetings can have "breaks" which are scheduled time that is not an agenda item.
* Sven has fixed the invisible button problem. Now buttons (almost all cases -- if you see any more invisible buttons let Sven know) appear in a nicely styled 3-D purple.
* Take a look at the new meeting list reformatted look much better, as well as a the meeting clone page
* Performance: I finally re-designed the way that users are sourced. Before: every page would download a list of users in the server, which for the current production server is about 1000+ users which added around 230K to everypage. Obviously slowing the page for slow networks. This amounted to about 20-30% of the size of meetings or discussion topics. Now: this is downloaded separately, and stored in browser session storage so it should only be downloaded once per user session. This should make a realistic 25% improvement for very slow networks.
* Front Page Roles: used to list the roles you belong to. Now it lists all roles, and marks the ones you belong to.
* Meeting clone will WARN you if you are creating a meeting in the past, or if you are creating a meeting so close to the meeting time that the email will be immediatley sent.
* SendEmail uses the regular way to assign people to the mail (it had one of the old ones)
* Tons of internal cleanup which you won't see, but more than 300 source files removed


# September 2016

* Action Items have a "status list" view more useful for presenting status of all deliverables
* Creating a "Linked URL" now makes a history item and shows up on the recently changed list
* server side work done for "doodle-like" capability, but still needs a user interface
* Calendar integration (very preliminary - but try it)
* meeting info it auto save
* main meeting edit icons are now a drop down (like everything else)
* Confusing way meeting description came up without closing meeting info is changed
* Small inconsistenciec between the way comment appear on different modes eliminated
* create actino item has new way to enter assignees, and you can enter multiple
* due date defaults to 7 days (instead of now)
* user "auto image" (the letter in a circle) now appears immediately instead of after visiting profile page
* Clone meeting shows when an agenda item is a linked topic


# August 2016

* When you delete a document, and then upload a new version of that document, it will undo the delete
* Generating mintes always create a new discussion topic .... never overwrites the old one, in case you had some changes you did not want to lose.
* Admin pages updated to new UI
* Generating minutes automatically adds a label for 'Minutes' and it creates the label if not already available in the workspace.

# June 2016

* Email is now done from a template to allow for more effective styling of the email.  

# May 2016

* Revamped the UI finally to have the real menus for the Weaver Style.   Got rid of the blue glow background, and went with a simple bar at the time.  Main base has workspaces and sites, and workspaces shows the most recent workspaces you have visited.  Search space is also in that main bar.   Added a breadcrumbs below the main bar.   Workspace pages have a row of tabs at the top to guide you to the main parts of a workspace that you are on.  


# February 2016

* Switched the editor to TinyMCE which handles post of formatted text far better than the other.  The UI is a little less bootstrap-ish, but the new editor work well. Had to disable the automatic refresh in meetings because for some unknown reason this causes problem interacting between Angular and TinyMCE.
* Attach action item to topic or agenda now has an integrated way to create new action items in the same pop up moded dialog box and so the capability is consistent between topics and agenda items.
* New feature to make agenda items looks like spacers, for coffee breaks, lunch and dinner breaks.
* Main meeting agenda view allows moving items up and down in agenda.  Agenda item status indicator positioned to the far right.

# January 2016

Fixed a couple of rough edges of getting others signed up with user accounts.
* You still add users to the 'Members' role by using their email address.
* There is a new menu option to send an invitation email.  It appears on the pull-down from their email address in the list of addresses.
* That brings up a dialog with a suitable message in it letting them know about the project, but you can edit this message to personalize it and let them know why they are getting the invite.
* This is handed to the identity server, which sends the invite, and include the special key they will need to verify their email address.  That means with a single email they click a link and are fully verified as owning that email.
* They will be presented with the screen to set their name and password immediately.  There is no shortcut, they have to set a password, but this is literally the first thing they see.
* After setting the password, they are immediately redirected to the home page for the project and they are fully configured.  Their profile is automatically created.


Expanded from 2 to 5 kinds of "comments" that you can create/use in a discussion thread:

* Comment type, not new but now has draft mode to make it easier to save partially completed comments, and prevent email from going until you complete the comment.
* Proposal type - not new, but now has a draft, open, and closed mode.  Closed mode prevents changed to responses, and offers a space to record an "outcome"
* Question type - like a proposal in that people can created responses, but the responses are free form and without voting.  Also has an outcome
* Meeting entry - not editable, but just a placeholder in the stream of comments that shows where a meeting occurred, and allows you to navigate there.
* Minutes - just like a comment except these do NOT send an email message, and instead are included in the meeting minutes that are generated.

Linking Meetings and Discussion Topics
* A meeting agenda item (AI) can be associated with a discussion topic (DT). They share all the same comments / proposals / questions.  The meeting shows (on the AI) only the items from a week earlier to a week later than the meeting, the DT shows all of them.
* When looking at a DT, the meetings that are associated appear as new elements inside the list of comments.  So comments that happened before and after the meeting will appear before and after the meeting token in the thread.  You can not edit these entries in the list -- they are display only, and you can use them to navigate to the meeting.
* You can create "Minutes" type comments only in the meeting view, but they can be seen in both meetings and in DT.  The idea is that as you run the meeting, for each AI you create a Minutes entry.  They act just like comments, except when the minutes are created, they will be included in the minutes.
* All comment types have a 'draft' mode which only the creator can see.  Later it is 'posted' to allow other to see.  The email message is send only after the comment is posted.  
* New kind of comment called a Question which is like a proposal, but you don't have to consent or object.   
* Questions and proposals have a "outcome" field.  They can be "closed" (which prevents further update of the responses) and at that time the originator is prompted to enter an outcome which is a summary of the entire thing. 

# December 2015

* Using pop-up moded dialog boxes to make responses to proposals and other places where the in-line editing was not working well.
* Re-implemented the document picker as a two-column moded dialog:  all documents available on the left, and selected documents on the right.  Move document to the right to "attach" it to the object.  Advantage is that this lists all the documents without having to type anything (as the type-ahead required).  New document picker used in meeting agenda items, discussion topics, & email message attachments.
* Meetings have a way to indicate whether you plan to attend, and a place to put attendees.
* Proposals have an "empty" response for you automatically when you have not responded.  Makes it more obvious that it is a proposal requiring a response.  And there is a button to make it easier to make a response.
* Comments and proposals have a drop down menu for all operations.


# November 2015

* New **Decision** objects!  A decision is a new kind of object and it has a page listing all the decisions.  Hooks are made to create a decision from a proposal, and to link the decision back to the proposal, and from proposal to the decision.
* Meetings can be associated with a role other than Members.  Notification sent to members of that role.
* Role management made to be a single page, with Angular components displaying the selected role and updating back to the server.
* Role show users as icons in the main list so you can at a glance by icon see who is in which roles.  Icons are circular now.
* Complete rewrite of the email sending system.  Email messages (to send, and already sent) are kept in a separate JSON format file in the project folder.  Background thread that sends email never touches the regular project page.  A problem with a very slow SMTP server was blocking user requests, and this will never happen.  Foreground user action action, and timer events, only generate the email into the new email file.  Sending of the email is always separate thread, separate file, never blocking foreground.
* Putting email in a separate file cut the size of the regular file in half.
* Found and fixed four or five concurrency problems.  The thread locking was being unlocked on some loops when the calling routine was still holding data.  Implemented a test to assert that locks are not held going into routines that are going to unlock.
* Implemented a new ScheduledNotofocation class for all forms of timed notifications: auto notification of new comments, auto notification of new topics, auto notification of responses to proposals, activities now auto send notification to new assignees.  The new mechanism makes it easy to implement new kinds of timed notifications.
* Replaced all use of `java.util.Vector` with `java.util.ArrayList`.
* Replaced all most use of `String[]` with `List<String>`


# Oct 8, 2015
* Address authentications issues in IE and other browsers.  Login is mostly automatic.  This coordinated with changes in the SSOFI Identity Provider which is publicly available.
* Action item display more consistent across various views.  
* Action item prospects now displayed as three circles (green, yellow, red) which are clickable to change prospect status.
* Project landing page circle graphics are clickable/navigatable
* Action items have labels, and filtering works
* See presentation/tutorial on [finding documents including the "folder" mode](http://www.slideshare.net/kswenson/finding-documents-in-cognoscenti)
* Simplified how labels are made (fewer clicks needed)

# September 28, 2015
* Terminology change propagated through code:  project to workspace, goal to action item, note to topic. 
* Workspace has an attribute to a "parent" workspace 
* Filled in workspace landing page: new SVG diagram showing relationship to parent, and all the children as well.  Shows a summary of current information about the workspace.  Made all the generic links to projects point to this display (instead of list topics).
* Enhanced operational meeting to allow editing of action item due date and status with a moded dialog.  Action item status displayed, and action items are in order of due date
* experimented with sorting comments in reverse chrono order.
* Generate minutes expanded to include a lot more detail of the meeting, including a link back to the meeting itself.
* email is sent for every comment or topic created, leveraging the new background processing mechanisms.

# September 19, 2015

* Completed the implementation of scheduled email send: UI for setting the schedule time.
* Enhanced background processing now asks each page for the next background event it needs to do.  Then it finds all the pages that are overdue, and performs the background action until the page is no longer over due.
* Meeting reminders email implemented using this.
* Eliminated two other background TimeEvent classes that are no longer needed now that a generalize background processing mechanism is working.

# September 11, 2015

* Automatic login implemented using SSOFI Lightweight Auth Protocol (SLAP).  Page loaded from server when not logged in will quickly poll the identity server, and if logged in there, will automatically log you into the server using that identity.  Should make it really easy to use multiple servers with hyper links between them.
* Real logout: clicking logout will also log you out of the identity server.  Thought about this a long time, because you may be using the identity server for many application.  Why should logging out of one application log you out of the identity server that effects all applications?  Simple reason: when you do log out, you probably really do want to change identity.  It was always a pain in the past figuring out how to get to the identity server in order to log out of it, and log in as someone else.  Decided in the end that people will never log out of application -- just close the browser -- but when they do log out, they want to change identities.  In any case, if you didn't want to change identities, just log in again.  It should be a rare situations that this is a problem, and being able to easily log out of the identity server is a huge benefit.


# September 8, 2015

* Added a status to meeting agenda items so that they can be marked as being in good shape (green), caution (yellow), and warning something is wrong (red).
* Added a meeting type to MeetingRecord.  Circle is the earlier meeting, and operational meeting is the new type that uses a status on the agenda items
* Redesigned the bootstrap for new installs.  Recent additions had made this less than automatic.  
* Default data folder C:\CognoscentiData\ is used if no setting made
* The data folder and all subfolders for this are created automatically if they do not exist.  There is little risk in creating folders.
* Better handling and defaulting of the key data folders internally.
* SSOFI initialization comes completed from the confix.txt parameters.  No need for a ssofi.config
* Removed a lot of code that is used only for the OLD repository style (the oldattach olddata folders)  Lots of elimination of technical debt.
* Added code to migrate the two remaining files that might be hanging around in the old repository style.

# August 25, 2015

* Completed the conversion to Angular of the entire UI.  (Not all the UI is Angular, but all of the ones with client side interaction are now AngularJS.  All the GWT and YUI code has been removed.)
* Both comments and proposal are available on meetings.
* Rearranged the navigation bar to make meetings a top level item.  There is only one task list, and check boxes allow display of completed or future goals.  
* Reposition terms:  goals are called action items, notes are now topics, projects are going to be called workspaces (not done yet)



# June 3, 2015

*     Added a new TextAngular? WYSIWYG Editor for notes. This plays with Angular well, and should be acceptable for use in lots of fields which are markdown today. Added the associated fonts-awesome CSS and fonts support.
*    Added Labels: ability to define them, and color them. These will be used for grouping and filtering documents, tasks, and notes. The goal is to eliminate Goal Priority and instead use a label to identify high priority goals, or to search and find all such goals.
*    Updated the UI for personal settings in the project to be Angular. simplified and beautified.
*    Updated the UI for permissions (roles support). Added ability to color a role just like the labels. (Roles will function as a label, except there are also a group of people associated.)
*    Updated the UI for putting people into roles to use the autocomplete (typeahead) capability built into Angular.
*    Consolidated Meeting functionality to make more available directly from the MeetingFull? page. It seems that this is a more logical place to "hang out" while viewing and running a meeting. This reduced the amount of navigation from this point. 

# May 26, 2015

*    Upgraded all the Meeting UI with angular and bootstrap support.
*    Used bootstrap form entry styling on all the form fields. Makes a big box to type into. Styles the buttons using bootstrap styles. The MeetingList?, Meeting, AgendaItem?, CloneMeeting? all got this same treatment.
*    The list of AgendaItems? now calculate the time that they should appear. They are numbered, and the numbering is maintained in the code. There is now a pull down menu for every row, offering options to move the row up and down, and to delete the row (send it to the backlog). Should be a big improvement in usability.
*    Rewrote the page for sending email from the project. When adding "also to" addresses, it autocompletes from a list of people in the project. The attachments are added individually, and again there is an auto complete. Users and documents are removed with drop down menu for removal.
*    Email Generator is a persistent object, so you can create this, and save it, come back to it later and send. Soon we will have scheduled send capability.
*    Added Meeting support into Email Generator, so you can create an email for a meeting, and the meeting info (like the minutes) are automatically added into the email when it is sent.
*    All meeting agenda items can have documents attaches during the planning phase, and during the running phase. The list of documents from all action items is consolidated to the meeting page. They are also included as links in the email messages about the meetings.
*    Meeting minutes have actions items and attachments included, with links that allow you to go right to the document/goal.
*    Rewrote the document list page to use Angular. Now has the instant filter capability ... type a few letters and all matching documents are found. Each document has a pull down menu with things that can be done to that document.
*    Rewrote the User task lists to use Angular and also this filter feature. Check-boxes now select between whether you see completed tasks, active tasks, future tasks, or any combination of these.
*    Rewrote the Sent Email page to show not only the email messages, but also the Email Generators that have been created. This is the page to find existing generators. 

# May 15, 2015

*    Agenda items can have associated documents. Type a few letters of the document, and autocomplete (typeahead) gives you the list of matching documents to choose from. 
