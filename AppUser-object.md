AppUser object represent a user who work with server. it can be authenticated user or anonymous user

Field name|Type|Allowed value|
----------|----|-------------|
login|String|any value|
name|String|any value|
email|String|standart email address|
pwd|String|any value|
status|Enum|UNKNOWN,NOT_VERIFIED, REGISTERED,DELETED,WAITING_FOR_VERIFYCODE, VERIFYCODE_NOT_SENT,WAITING_FIRST_ENTERING,RESET_PASSWORD_NOT_SENT,TEMPORARY|
error|String|localized error message (if occur)| 
redirect|String|*reserved*|
authMode|Enum|DIRECT_LOGIN, LOGIN_THROUGH_TOKEN|
applications|List\<Application\>|list of available applications|
attachedFile|Attachment|user's avatar|
pwd_new|String|any value|
pwd_repeat|String|any value|
roles|List\<String\>|list of roles (depend on context)|








>**example:**
```javascript 
  {"authUser":{"login":"k-zone@ya.ru","pwd":"123"}}
```   
