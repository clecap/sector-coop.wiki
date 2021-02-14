
![sequence diagram](https://github.com/clecap/sector-coop/blob/main/Documentation/Graphics/Sequence-Diagram/Sequence_Diagram_20201217-page-001.jpg)<br>
Figure 3.5: Sequence diagram of a blockchain-based publishing system

The sequence diagram in figure 3.5 shows the flow and interactions of multiple components of the blockchain-based publishing system. The nodes in this system are:

Identity storage that supports CRUD operations for sector account and only receives encrypted user data. It serves as a private backup for user data, so users only have to hold on to their sector account password

Document storage that stores documents. Before accepting a new document, it needs to calculate the Document Hash and check if the hash is present in an accepted transaction on the blockchain. This node can also be searched to retrieve a stored document

Patron: Signs other identities in the blockchain to give them tokens. This can for example be a university. To become a patron the signature needs to be signed by a super identity which can either be one central super identity or part of a key hierarchy (similar to SSL certificate hierarchy). For example, a university could be such a patron, handing out tokens to its researchers.

User Client: JS User interface, which handles most of the logic. Allows login to the identity storage to downloaded one’s own user data and display it. One can handle its identities here, create new identities, apply to a patron for tokens, use tokens to upload a new document and search for documents. Should also support exporting and importing data blobs, such that users don't have to use the Identity Storage or can make backups for themselves.

BlockChain: An Ethereum private blockchain used to verify certain events happening in our system. The blockchain saves public identity information, document hashes and claims about identities.

