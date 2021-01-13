API Reference
-------------
### Authentication
    
Through authentication, the user proves his identity. Password is used.

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/auth/register|create a new sector account.|{"username":"someone","password":"SHA256(password)","encr":"encr(AES256Key)","datablob":""}|{"success": boolean,"errors":[]}|
|POST|/auth/authenticate|login a user to sector account.|{"username":"somebody","SHA256(password)":"anyone"}|{"success": boolean, "errors":[],"sessionKey":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.<br>eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.<br>SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"}|

### Storage Requests

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/requests/storage-request|Author/User sends a request to the system|{"publication_title":"julius caesar","description":"It is hard to imagine a world without Shakespeare...."}|{"type":"storage_request","success":true}|
|POST|/requests/approve|Admin user approves the request sent my a publisher to the system|{"id":1,"status":true}|{"type":"approve","success":true}|
|GET|/requests/get-requests|Admin views lists of all pending requests to the system|{"publication_title":"julius caesar","description":"It is hard to imagine a world without Shakespeare...."}...|{"type":"get_requests","success":true}|

