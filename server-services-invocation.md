primary path|type|add path|parameters|description|result
---------|----|------|--------|---------|----------
session|GET|||get current user|AppUser
session|GET|avatar||get avatar of current user|Stream
session|PUT||AppUser|update current user(deactivate)|AppUser
session|POST||AppUser|authentication and create session|AppUser
session|DELETE|||destroy current session|~~url~~ Outcome
session|PUT|lang|form data|change lang|Outcome
session|GET|captions|form data|get application captions|Outcome
session|POST|signup|form data|signup new user (through verification)|Outcome
session|POST|verify|form data|verify code and register user|Outcome
session|POST|resetpassword|form data|reset password|Outcome
~~application~~ session|GET|roles||get available roles of current application|~~List~~ Outcome
~~application~~ session|POST|regapp|form data|registration an application by template|Outcome
~~application~~ session|POST|unregapp|form data|delete an application|Outcome
file|POST|upload|form data|upload file into server|~~tempFileName~~ Outcome
applications|GET|||get available applications list|List\<Application\>
applications|GET|{id}||get an application|Application
applications|PUT|{id}|Application|update an application|Application
applications|POST||Application|compose an application|Application
applications|DELETE|||delete an application|Outcome
users|GET|||get available users list|List\<AppUser\>
users|GET|{id}||get a user|AppUser
users|PUT|{id}|AppUser|update a user|AppUser
users|POST||AppUser|compose a user|AppUser
users|DELETE|{id}||delete a user|Outcome
invitations|GET|||get available invitations list|List\<Invitation\>
invitations|GET|{id}||get a invitation|Invitation
invitations|PUT|{id}|Invitation|update an invitation|Invitation
invitations|POST||Invitation|compose a invitation|Invitation
invitations|DELETE|{id}||delete an invitation|Outcome
workspace|GET|||get current workspace|Workspace
workspace|PUT||Workspace|update workspace|Workspace
workspace|GET|url||get workspace url|make redirect
    


