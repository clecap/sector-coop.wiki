Api Reference
-------------
### Authentication
    
Through authentication, user prove his identity. Password is used.

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/auth/register|Register a new user to the system.|{"name":"someone","username":"somebody","email":"someone@uni-rostock.de","password":"anyone","confirmPassword":"anyone"}|{"type":"register","success":true}|
|POST|/auth/authenticate|Login a user. A session token is returned for later authentication.|{"username":"somebody","password":"anyone"}|{"type":"authentication","success":true,"payload":{"username":"someone","role":"user"}},<br>"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.<br>eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.<br>SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"}|

### Storage Requests

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/requests/storage-request|Author/User sends a request to the system|{"publication_title":"julius caesar","description":"It is hard to imagine a world without Shakespeare...."}|{"type":"storage_request","success":true}|
|POST|/requests/approve|Admin user approves the request sent my a publisher to the system|{"id":1,"status":true}|{"type":"approve","success":true}|
|GET|/requests/get-requests|Admin views lists of all pending requests to the system|{"publication_title":"julius caesar","description":"It is hard to imagine a world without Shakespeare...."}...|{"type":"get_requests","success":true}|

### Document Management

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|POST|/doc/request-specialization|Admin sends a request to the system for documents belonging to a particular area of specialization|{"specialization-name":"Engineering"}|{"type":"request_specialization","success":true,"payload":{"title":"julius caesar","author":"William Shakespeare"...}}|
|POST|/doc/disable|Admin sends a request to disable a publication from view|{"id":1,"status":"disable"}|{"type":"disable","success":true}|

### Document review

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|GET|/review/get-review|User after accessing a publication is prompted by the system for a review|{"id":1,"publication_title":"julius caesar","description":"It is hard to imagine a world without Shakespeare...."}|{"type":"get-review","success":true}|
|POST|/review/send-review|User sends a star rating of the publication|{"id":1,"rating":5}|{"type":"send-review","success":true}|

### User Management

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
|GET|/user/get-users|get all users of the system with their roles|{"id":1,"name":"julius caesar","email":"me@me.com","role":"Admin"}|{"type":"get-users","success":true}|
|POST|/user/disable|admin disables a user from having access|{"id":1,"status":false}|{"type":"disable","success":true}|

### Query Request

|Method|Path|Description|Sample Request|Sample Response|
|--- |--- |--- |--- |--- |
