primary path|type|add path|parameters|description|result
---------|----|------|--------|---------|----------
session|GET|||get current user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|GET|avatar||get avatar of current user|Stream
session|PUT||[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|update current user(deactivate)|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|POST||[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|authentication and create session|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
session|DELETE|||destroy current session|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
session|GET|users||get users who are member of current application|List\<[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)\>
:soon:session|GET|invitations||get users who were invited to use current application|List\<[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)\>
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
:soon: applications|GET|||:small_red_triangle: get available applications list|List\<[Application](https://github.com/flabser/2next/wiki/Application-object)\>
:soon: applications|GET|{id}||:small_red_triangle: get an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|PUT|{id}|Application|:small_red_triangle: update an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|POST||Application|:small_red_triangle: compose an application|[Application](https://github.com/flabser/2next/wiki/Application-object)
:soon: applications|DELETE|||:small_red_triangle: delete an application|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: users|GET|||:small_red_triangle: get users list|List\<[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)\>
:soon: users|GET|{id}||:small_red_triangle: get a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|PUT|{id}||:small_red_triangle: update a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|POST|||:small_red_triangle: compose a user|[AppUser](https://github.com/flabser/2next/wiki/AppUser-object)
:soon: users|DELETE|{id}||:small_red_triangle: delete a user|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: invitations|GET|||:small_red_triangle: get invitations list|List\<Invitation\>
:soon: invitations|GET|{id}||:small_red_triangle: get a invitation|Invitation
:soon: invitations|PUT|{id}|Invitation|:small_red_triangle: update an invitation|Invitation
:soon: invitations|POST||Invitation|:small_red_triangle: compose a invitation|Invitation
:soon: invitations|DELETE|{id}||:small_red_triangle: delete an invitation|[Outcome](https://github.com/flabser/2next/wiki/Outcome-object)
:soon: workspace|GET|||get current workspace|Workspace
:soon: workspace|PUT||Workspace|update workspace|Workspace
workspace|GET|url||make redirect to workspace|

:small_red_triangle: - administrator's credentials
    


