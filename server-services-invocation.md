primary path|type|add path|parameters|description|result
---------|----|------|--------|---------|----------
session|GET|||get current user|AppUser
session|GET|avatar||get avatar of current user|Stream
session|PUT||AppUser|update current user(deactivate)|AppUser
session|POST||AppUser|authentication and create session|AppUser
session|DELETE|||destroy current session|~~url~~ Outcome
:soon: session|PUT|lang|form data|change lang|Outcome
:soon: session|GET|captions|form data|get application captions|Outcome
session|POST|signup|form data|signup new user (through verification)|Outcome
:soon: session|POST|verify|form data|verify code and register user|Outcome
session|POST|resetpassword|form data|reset password|Outcome
session|GET|roles||get available roles of current application|~~List~~ Outcome
:soon: session|POST|regapp|form data|registration an application by template|Outcome
:soon: session|POST|unregapp|form data|delete an application|Outcome
file|POST|upload|form data|upload file into server|~~tempFileName~~ Outcome
:soon: applications|GET|||get available applications list|List\<Application\>
:soon: applications|GET|{id}||get an application|Application
:soon: applications|PUT|{id}|Application|update an application|Application
:soon: applications|POST||Application|compose an application|Application
:soon: applications|DELETE|||delete an application|Outcome
:soon: users|GET|||get available users list|List\<AppUser\>
:soon: users|GET|{id}||get a user|AppUser
:soon: users|PUT|{id}|AppUser|update a user|AppUser
:soon: users|POST||AppUser|compose a user|AppUser
:soon: users|DELETE|{id}||delete a user|Outcome
:soon: invitations|GET|||get available invitations list|List\<Invitation\>
:soon: invitations|GET|{id}||get a invitation|Invitation
invitations|PUT|{id}|Invitation|update an invitation|Invitation
invitations|POST||Invitation|compose a invitation|Invitation
:soon: invitations|DELETE|{id}||delete an invitation|Outcome
:soon: workspace|GET|||get current workspace|Workspace
:soon: workspace|PUT||Workspace|update workspace|Workspace
workspace|GET|url||make redirect to workspace|
    


