## Configuration

If you are setting up a Cognoscenti server, understand that Cognoscenti requires a SSOFI authentication server.  You have two options:

(1) Use the public server at [https://interstagebpm.com/eid/]  A user would go to that site, and register a password with their email address.   That server will handle sending the email, and remembering the password safely.  Using that same password you will be able to log in to all the Cognoscenti servers that use this option.  However, you have to have access to the internet to be able to log in.

(2) Set up you own SSOFI server.  It is free on Git Hub [https://github.com/agilepro/ssofi-provider].  It is not too difficult to set up, but you WILL have to properly configure it to talk to an email server, so that it can sent the email challenge to register people.

Recommendation is to use option 1 if both the users and the server have a reliable internet connection.

## Why use an authentication server?

Cognoscenti is designed to be a completely federated system.  Users might have their own site where their own projects are, but they will also participate in other user's projects, just as they will have others working in their projects.  A given user might be part of several, or even dozens of different Cog servers.  Managing separate passwords at each site would be a nightmare.  With the authentication server, you log in once, and access each server without having to log in again.

It is safer: your password is only in one place, and it is properly encrypted.  When you change your password, you change it in one place.  Immediately after changing your password, that password applies for access to all Cog sites.

## Why do I need to Register an account on SSOFI provider?

You global ID will be your email address.  Because of the way that email works, that is guaranteed to be globally unique.  No matter which Cognoscenti site you go to, action items assigned to that email asddress, and objects owned by that email address will belong to you.  Roles that include that email address will be available to you.

Registration is necessary only to give a password to use for logging in.  The SSOFI provider will send an email in order to prove that you own that mail box.  Once you do, the link in that email message will allow you to set (or later reset) your password.  

You will also set up a display name which will be passed to the Cognoscenti server. You probably want to set up a full name.

## What About Access Control?

One of the main features of Cognoscenti is to properly control access to resources.  If you are not a member of a project (nor a player of any of the roles) you will only get access to that project's "public" topics and documents.  Cognoscenti relies on the authentication server (SSOFI Provider) to prove tha tyou are who you say you are.  After that, it is entirely up to Cognoscenti to determine what you can and can not see.

## What is the User Profile?

As Cognoscenti works, it is going to store some information for you personally.  It put that information into a file called a profile.  

The reason that it asks if you want to create one is because sometimes people change their email address.  You email address is your ID, but Cognoscenti will allow you to have any number of email addresses.  This is important because today you might be mary.smith@company.com and tomorrow you might be mary.jones@gmail.com.  Things happen, and sometimes you have to change your email address.  

Imagine that you are logging in as mary.jones@gmail.com for the first time.  You already have a lot of documents and projects under the id mary.smith@company.com.  When you log in as mary.jones the Cognoscenti server does no know whether you are a new user, or just a user who changed email address.

If you are a new user, go ahead and create a profile, and you are good to go.  If, however, you want to use the old profile, and just associate a new email address with it, you need to do things a little different.  Press "Cancel" and go back to the SSOFI login screen.  Logout and log in as your OLD email address.  Then use the ADD ID function, to return to the SSOFI provider.  This time log in using your new ID.  Once this is done, BOTH email addresses -- both IDs -- will belong to the same user profile.  Any resources assigned to either email addresses will automatically be associated with your profile.

## Open ID?

Originally Cognoscenti was set up to authenticate using Open ID protocol.  However, OpenID resources are no longer available and has been largely replaced by OAuth2.  It is a goal to move Cognoscenti to using OAuth2 for authentication.  Until that development work is done, Cognoscenti requires a SSOFI provider.  Recent work has extended the protocol between Cog and SSOFI using a proprietary extension, so it is no longer strictly OpenID in all cases.  Moving, some day, to OAuth2 might make the SSOFI server obslete.