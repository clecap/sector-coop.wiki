**Glossary/Terminology**

**Blind signature:** A way of having a party sign something without the party knowing what it exactly signed and later still being able to verify the signature. See https://cryptpad.fr/code/#/3/code/edit/b09386c4602332ab09e1d119b4c3bb9b/

**BlockChain:** An Ethereum private blockchain used to verify certain events happening in our system. The blockchain saves public identity information, document hashes, and claims about identities.

**Datablob:** Encrypted user data related to a user account saved in the Identity Storage of a user. The encryption is based on the AES256 key which is also attached to the user account but encrypted using the password. The identity storage should at no point be able to decrypt the datablob.

**Document:** Any file (usually pdf) that is uploaded to the document storage. Can either be a new paper, a new version of an existing paper, a comment, or a review of a paper. For the document storage to accept a document its hash must be present on the blockchain and verified such that the author of the document has paid the required amount of tokens.

**Document Hash:** The Sha256 hash of a document. Needs to be part of a transaction that adds the document to the system such that the document storage can find the document on the blockchain.

**Document Storage:** A storage component that accepts documents and can be searched. Before accepting a new document, it needs to calculate the Document Hash and check if the hash is present in an accepted transaction on the blockchain. Can also be searched.

**DSA:** Digital Signature Algorithm, a way of digitally signing documents that can be adapted to perform blind signatures. See https://cryptpad.fr/code/#/3/code/edit/b09386c4602332ab09e1d119b4c3bb9b/

**EthrDID:** Refers to the data structure used to store identity data as imposed by https://github.com/uport-project/ethr-did, an EthrDID is part of each Pseudonym/Identity.

**Identity Storage:** A storage component that only supports CRUD operations for SecTor Acc and only receives encrypted user data. It only serves as a private backup for user data, so users only have to hold on to their SecTor Acc password.

**Patron:** A special identity on the blockchain that is allowed to sign other identities to give them tokens. This can for example be a university. To become a patron the signature needs to be signed by a super identity which can either be one central super identity or part of a key hierarchy (similar to SSL certificate hierarchy). For example, a university could be such a patron, handing out tokens to its researchers.

**Pseudonym/Identity:** Pseudonym and identity are used synonymously across different documents as a pseudonym was part of the original problem description and identity arose as a synonym for DID which had become the underlying technology for pseudonyms/identities.

**RSA:** Rivest-Shamir-Adleman, a public-key cryptosystem, relatively simple to implement and with existing implementations of blind signature, was however considered to be too insecure for our intents. See https://cryptpad.fr/code/#/3/code/edit/b09386c4602332ab09e1d119b4c3bb9b/

**SecTor Acc:** A useraccount on our Identity Storage system. The Identity storage sees a username and linked to it a datablob. Given the correct password, the identity storage will allow reads, updates, and delete to the user account and datablob. One SecTor Acc may have any number of identities.

**Token:** A sort of currency that is bound to identity and cannot be traded with other identities. By registering an identity with a patron, one is granted tokens. To submit documents one needs to make a transaction that costs a certain amount of tokens.

**UserClient:** JS User-interface, which handles most of the logic. Allows login to the identity storage to downloaded one's own user data and display it. One can handle its identities here, create new identities, apply to a patron for tokens, use tokens to upload a new document, and search for documents. Should also support exporting and importing data blobs, such that users don't have to use the Identity Storage or can make backups for themselves.