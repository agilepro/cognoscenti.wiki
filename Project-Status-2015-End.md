# Cognoscenti Status - Dec 2015

This year has seen Cognoscenti come a long ways.  

# Overview of Current Functionality

Cognoscenti (a.k.a. Weaver) is a collaborative environment designed to help teams work together.  This high level summary of what exists today does not go into depth about capabilities or why they are constructed in a particular way.

* **Identity**: SSO login once and access any number of servers, sites, and workspaces.  User manages their own profile with email address, icon photo, preferences on each workspace for following, notified of changes, and whether to use as a template.

* **Workspaces**: a user created place where things can be stored and shared with clear access rules.  Workspaces can be created at any time, and frozen or deleted later.

* **Roles**: each workspace has an open ended set of roles.  Individuals can be added and removed from roles.  Roles can be associated with documents, meetings, discussion topics, and action items.

* **Document attachments**: upload and download documents of any size.  Versions are kept of each update.  Tagging, access control, association with role, description, anonymous protected download, versioning, easy to email link to a role or a list of individuals.  A document in Cog can be linked to a document at a remote repository, and can be synchronized with that, as a way to make access controlled documents available to team members who would not otherwise have access to them.

* **Discussion topics**: users create topics, create comments, create and respond to proposals.  Proposal can become a decision.  Discussion topics can be tagged.  Access control allows them to public or private.  Name, timestamp, and history of changes.  List of relevant attachments.

* **Meetings**: Workspaces have a list of meetings. Meetings can be cloned, meeting can be planned, run, and completed.  Meeting associated with a role and have a scheduled start time and duration.  Each meeting has a list of agenda items, each with a duration.  Resort the agenda order.  Calculates schedule for meeting from agenda item durations.  Assignee to agenda item.   Comments and proposals on each agenda item, responses to the proposals, and can create a decision from that.  Meetings generate minutes reports, which are linked to the meeting and can be emailed around.  Agenda item backlog is a place to move agenda items to and from.

* **Action Items**: synopsis and description.  Assigned to multiple people.  due date, start date (captured automatically), end date (captured automatically).  State: future, offered, accepted, waiting, completed, skipped.  All active action items from any workspace appear on personal workitem list.  Daily email of all active workitems sent to user.  Status (red, yellow, green),  Text status.  List of accomplishments to date include who did it, and timestamp.  History of all changes to the action item.

* **Decisions**: a searchable list of all decisions, who and when created.  Usually these are created from proposals on discussion topic or agenda items which have been accepted by users and they are linked to the proposal they came from.

* **Sites**: collections of workspaces that are "owned" by one account.  This while a workspace is all about access control to information, the site is about billing

* **Federation capability**: ability to synchronize a workspace from one site to another:  documents, discussion topics and copied.  Action items are copied in a special way: a remote action item link.  No privileged access: replicates only the view that the specified user can see. One way synchronization option. 

* **Email**: an easy way to send discussion topics (linked or fully copied into message), document (links or fully attached), meetings (link with abbreviated contents).  Automated email is sent when a comment created, a proposal made, a reply to a proposal, an action item is assigned, a request to join a role, request for a site, and error messages.  Daily digest includes all active action items, and a list watched projects that changed in any way.

* **Administration capabilities**: new requests for sites, allocating a site to a new account, tracking all errors encountered by anyone, statistics of the running server, monitoring email connection, removing users, deleting workspaces, garbage collecting space from deleted workspaces.

# Changes this Year

2015 brought a completely redesigned user interface based on Angular




