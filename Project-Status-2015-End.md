# Cognoscenti Status - Dec 2015

This year has seen Cognoscenti come a long ways.  

# Overview of Current Functionality

Cognoscenti (a.k.a. Weaver) is a collaborative environment designed to help teams work together.  This high level summary of what exists today does not go into depth about capabilities or why they are constructed in a particular way.

* **Identity**: SSO login once and access any number of servers, sites, and workspaces.  User manages their own profile with email address, icon photo, preferences on each workspace for following, notified of changes, and whether to use as a template.

* **Workspaces**: a user created place where things can be stored and shared with clear access rules.  Workspaces can be created at any time, and frozen or deleted later.

* **Roles**: each workspace has an open ended set of roles.  Individuals can be added and removed from roles.  Roles can be associated with documents, meetings, discussion topics, and action items.

* **Document attachments**: upload and download documents of any size.  Versions are kept of each update.  Tagging, access control, association with role, description, anonymous protected download, versioning, easy to email link to a role or a list of individuals.  A document in Cog can be linked to a document at a remote repository, and can be synchronized with that, as a way to make access controlled documents available to team members who would not otherwise have access to them.

* **Discussion topics**: users create topics, create comments, create and respond to proposals.  Comments can be linked to other comments (reply) and proposals can be linked to related proposals.  Proposal can be used to create a a decision.  Discussion topics can be tagged.  Access control allows them to public or private.  Name, timestamp, and history of changes.  List of relevant attachments.

* **Meetings**: Workspaces have a list of meetings. Meetings can be cloned, meeting can be planned, run, and completed.  Meeting associated with a role and have a scheduled start time and duration.  Each meeting has a list of agenda items, each with a duration.  Resort the agenda order.  Calculates schedule for meeting from agenda item durations.  Assignee to agenda item.   Comments and proposals on each agenda item, responses to the proposals, and can create a decision from that.  Meetings generate minutes reports, which are linked to the meeting and can be emailed around.  Agenda item backlog is a place to move agenda items to and from.  Agenda items can have attached documents and action items.  There are easy mechanisms to create an action item while running the meeting.

* **Action Items**: Represents an assignment of something to do to a particular user(s).  The thing to be done is described by a synopsis and description.  Can be assigned to multiple people.  Tracks due date, start date (captured automatically), end date (captured automatically).  Controlled by state: future, offered, accepted, waiting, completed, skipped.  All active action items from any workspace appear on personal workitem list.  Daily email of all active workitems sent to user.  Status (red, yellow, green),  Text status.  List of accomplishments to date include who did it, and timestamp.  Shwos a history of all changes to the action item.

* **Decisions**: a searchable list of all decisions, who and when created.  Usually these are created from proposals on discussion topic or agenda items which have been accepted by users and they are linked to the proposal they came from.

* **Sites**: collections of workspaces that are "owned" by one account.  This while a workspace is all about access control to information, the site is about managing the costs of the collaboration.

* **Federation capability**: ability to synchronize a workspace from one site to another:  documents, discussion topics and copied.  Action items are copied in a special way: a remote action item link.  No privileged access: replicates only the view that the specified user can see. One way synchronization option. 

* **Email**: an easy way to send discussion topics (linked or fully copied into message), document (links or fully attached), meetings (link with abbreviated contents).  Automated email is sent when a comment created, a proposal made, a reply to a proposal, an action item is assigned, a request to join a role, request for a site, and error messages.  Daily digest includes all active action items, and a list watched projects that changed in any way.

* **Administration capabilities**: new requests for sites, allocating a site to a new account, tracking all errors encountered by anyone, statistics of the running server, monitoring email connection, removing users, deleting workspaces, garbage collecting space from deleted workspaces.

# Changes this Year

2015 brought a completely redesigned user interface based on Bootstrap and AngularJS.  Bootstrap gave the user interface a face-lift including controls that glow blue when in focus, as well as pull down menus to allow more control without cluttering the space.  The AngularJS allows for a more direct interaction with the data.  Lists of data are better reflected into tables.  Filtering of records is offered for almost all of the lists to provide quick finding of what you are looking for.  An entire JSON API was put into place to support the asynchronous fetching and updating of project information.  

The second big set of changes were motivated by the activity to create a special version (a.k.a. Weaver) which is to support self-managed teams using a technique known as Sociocracy.  This brought the meetings, the agenda items, the decisions.  Comments and proposals are available on meeting agenda items and discussion topics, and are linked together.  Proposals and proposal responses were tuned to the needs of Sociocratic decision making.

The meeting support was adopted by several teams and used to run weekly meetings regularly.  The ability to include action items with status directly in agenda items of meetings, means it is quick and easy to review the status of efforts.  Note taking and generation of minutes makes it easier to keep a permanent record of what has happened over the period of time.

# Directions

Self-managed teams seems like a viable direction for use of Cog (a.k.a. Weaver).  There are project management systems, and personal management systems, but few systems that support meetings and the kinds of things that are needed to run a self-managed team.

# Gaps and Shortcomings

We have discussed many possible capabilities which have not yet been achieved, and here is a list of the known items that are planned to be addressed (soon).

* Cog was switched to a new in-place rich text editor, but that editor has serious shortcomings.  Pasting of rich text rarely works correctly.  Occasionally making indented lists does not work.  After much consideration it seems clear that another editor should be brought in to replace that.  (It seems likely that the newest version of the Tiny-MCE editor will be the preferred choice.) 
* Editing of text is still page based, and it is possible to lose edits by navigating away from the page.  Protections need to be put into place to prevent outright losing of text, either warning against navigations, or saving the temporary text some place.  Furthermore, some sort of auto-save should be implemented to prevent users from editing for long periods of time without saving, and subsequently be in danger of losing large amounts of work. 
* Meeting agenda items and discussion topic have a lot of overlap, and should be able to be connected.  The pattern of making a discussion topic, and then wanting to include it as an agenda item at a meeting seems natural.
* While the assignee of an action item is clear, the requester is not displayed or settable.  People want to be able to sign up to be informed about action item completion.
* Action items should have associated documents and discussion topics that the assignee would get automatic access to.
* Discussion topics have associated documents, but should also have associated action items.
* We have talked about more timers on things.  Due dates arrive, but there is little warning leading up to that, and no real penalty for crossing that.  Proposals need responses and there should be time spans for that.  Agenda items have time, and there should be better mechanisms to keep people on time.  Preparation for meetings should have time periods and warnings as well.  
* The text editor should be expanded to allow referencing users, documents, topics, etc easily while typing.
* Connections to repositories have diminished with the implementation of the new UI.  Accessing a document repository, browsing, attaching, and synchronizing in both directions is a very useful capability which should be brought back.
* Action Items could be rearranged with drag and drop in the old UI, but that also was lost in the transition to the new one.  This needs to be re-implemented to allow people to use the order of the activities as priority indicators.



