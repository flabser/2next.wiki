primary path|type|add path|parameters|description|result
---------|----|------|--------|---------|----------
session|GET|||get current user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|GET|avatar||get avatar of current user|Stream
session|PUT||[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|update current user(deactivate)|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|POST||[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|authentication and create session|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|DELETE|||destroy current session|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|GET|users||get users who are member of current application|List\<[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)\>
session|PUT|lang|form data|change lang|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|GET|captions||get all captions of the current application|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|GET|captions|{keyword}|get caption of the current application by keyword|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|POST|signup|form data|signup new user (through verification)|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|POST|verify|form data|verify code and register user|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|POST|resetpassword|form data|reset password|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|GET|roles||get available roles of current application|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: session|POST|regapp|form data|registration an application by template|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: session|POST|unregapp|form data|delete an application|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
file|POST|upload|form data|upload file into server|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: applications|GET|||get available applications list|List\<[Application](https://github.com/flabser/2next/wiki/Application-object)\>
:soon: applications|GET|{id}||get an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|PUT|{id}|Application|update an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|POST||Application|compose an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|DELETE|||delete an application|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: users|GET|||get users list|List\<[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)\>
:soon: users|GET|{id}||get a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|PUT|{id}|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|update a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|POST||[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|compose a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|DELETE|{id}||delete a user|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: invitations|GET|||get available invitations list|List\<Invitation\>
:soon: invitations|GET|{id}||get a invitation|Invitation
invitations|PUT|{id}|Invitation|update an invitation|Invitation
invitations|POST||Invitation|compose a invitation|Invitation
:soon: invitations|DELETE|{id}||delete an invitation|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: workspace|GET|||get current workspace|Workspace
:soon: workspace|PUT||Workspace|update workspace|Workspace
workspace|GET|url||make redirect to workspace|
    


