Outcome object use after some request as simple container for a result of the request

Field name|Type|Allowed value|
----------|----|-------------|
type|enum|OK,ERROR,WARNING
warningId|enum|VERIFY_EMAIL_SENDING_ERROR, RESET_PASSWORD_SENDING_ERROR, RESET_PASSWORD_ALREADY_SENT, INVITATION_SENDING_ERROR, USER_ALREADY_REGISTERED
errorId|enum|FORMDATA_INCORRECT, OLD_PWD_INCORRECT, FORMDATA_INCORRECT_FOR_PARSER, WEAK_PASSWORD, USER_EXISTS, EMAIL_IS_INCORRECT, SERVER_ERROR, USER_NOT_FOUND, UNKNOWN_APPLICATION_TEMPLATE, VALUE_IS_EMPTY, UNKNOWN_USER_STATUS
message|associated list| Any text. If it is caused by error or warning server will return localized message about the problem

>**example:**
```javascript 
  {"outcome":{"type":"OK","warningId":null,"errorId":null,"message":{}}} 
```    
