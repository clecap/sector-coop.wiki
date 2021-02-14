# Entity Relationship Diagram

### Entity relationship diagram for identity storage
![entity diagram](https://github.com/clecap/sector-coop/blob/main/Documentation/Graphics/UML/erd%20for%20identity%20storage.png)<br>
Figure 3.3: Database design for identity storage of a blockchain-based publishing system

Figure 3.3 shows the database design for identity storage of the blockchain-based publishing system. It contains a primary key that will auto-increment whenever a new value is added to the table, a name and hash password fields that will store the user’s credentials that will be used for authentication, an AES256 key field for user data encryption, and a datablob field which holds an encrypted value of the user details which includes: first-name, last-name, university, contact, email, phone, etc.

### Entity relationship diagram for document storage
![entity diagram](https://github.com/clecap/sector-coop/blob/main/Documentation/Graphics/UML/erd%20for%20document%20storage.jpg)<br>
Figure 3.4: Database design for document storage of a blockchain-based publishing system

The database design for document storage is as shown in figure 3.4, it contains a document hash field which is unique for each document in the database, this document hash field can also be used to search for that particular document in the store, object_url field; since the document will not be stored in binary form in the database rather they are uploaded to a folder at the root directory of the application and a reference to the document stored in the database, the object_url field is used to hold the reference to the document. The document storage database also has timestamp_uploaded and timestamp_accepted fields which hold the timestamp at which the document was uploaded and accepted by the node respectively. 
