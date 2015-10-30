AppUser object reflect a user who work with server. it can be authenticated user or anonymous

Field name|Type|Allowed value|
----------|----|-------------|
login|string|any value|
name|string|any value|
email|string|standart email address|
pwd|string|any value|
status|enum|UNKNOWN,NOT_VERIFIED, REGISTERED,DELETED,WAITING_FOR_VERIFYCODE, VERIFYCODE_NOT_SENT,WAITING_FIRST_ENTERING,RESET_PASSWORD_NOT_SENT,TEMPORARY|
error|string|localized error message (if occur)| 
redirect|string||
authMode|enum|DIRECT_LOGIN, LOGIN_THROUGH_TOKEN|
applications|list<Application>|
attachedFile|Attachment|
pwd_new|string|any value|
pwd_repeat|string|any value|
roles|list<string>








>**example:**
```javascript 
  {"authUser":{"login":"k-zone@ya.ru","pwd":"123"}}
```   
