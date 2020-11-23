Api Reference
-------------
### Authentication
    
Through authentication, user prove his identity. Password is used.

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/auth/register|Register a new user to the system.|{"name":"someone","username":"somebody","email":"someone@uni-rostock.de","password":"anyone","confirmPassword":"anyone"}|{"type":"register","success":true}|
|POST|/auth/authenticate|Login a user. A session token is returned for later authentication.|{"username":"somebody","password":"anyone"}|{"type":"authentication","success":true,"payload":"username":"someone","role":"user"},<br>"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.<br>eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.<br>SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"}|

### Storage Requests

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/requests/storage_request|Author/User sends a request to the system|{"publication_title":"oliver twist","description":"The story centres on orphan Oliver Twist...."}|{"type":"storage_request","success":true}|
|POST|/requests/approve|Admin user approves the request sent my a publisher to the system|{"id":1,"status":true}|{"type":"approve","success":true}|
|GET|/requests/get_requests|Admin views lists of all pending requests to the system|{"publication_title":"oliver twist","description":"The story centres on orphan Oliver Twist...."}...|{"type":"get_requests","success":true}|