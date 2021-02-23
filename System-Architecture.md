## Block Diagram
![block diagram](https://github.com/clecap/sector-coop/blob/main/Documentation/Graphics/UML/cmp_System-Architecture.svg)

Figure 3.1: System block diagram of a blockchain-based publishing system

User Client: block which handles most of the business logic like user account creation, a user log in, and other interaction with the rest of the nodes of the system.

Identity Storage: Which is a storage component that stores user account and user data.  user's data stored in this component are usually in an encrypted form.

Document Storage: Which is a storage component that holds the details of the document stored in this system including a link to where the actual document object is stored at upload/ directory located at the root of the application.  The document database allows everyone to search for published documents either by the hash of the document or by metadata.

Patron: The Patron is a node that is responsible for approving a pseudonym before it is allowed to publish a document in the system.