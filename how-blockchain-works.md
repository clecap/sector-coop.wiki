**How a Blockchain Works**

According to Harvard Business Review [[8,3]](https://github.com/clecap/sector-coop/wiki/reference/#3), Ianasiti and Lakhani explain how blockchain technology works in practical terms.
Here are five basic principles underlying the technology:

**1. Distributed Database** 

Each party on a blockchain has access to the entire database and its complete history. No single party controls the data or information. Every party can verify the records of its transaction partners directly, without an intermediary.

**2. Peer-to-Peer Transmission** 

Communication occurs directly between peers instead of through a central node. Each node stores and forwards information to all other nodes.

**3. Transparency with Pseudonymity** 

Every transaction and its associated value are visible to anyone with access to the system. Each node, or user, on a blockchain has a unique 30-plus-character alphanumeric address that identifies it. Users can choose to remain anonymous or provide proof of their identity to others. Transactions occur between blockchain addresses.

**4. Irreversibility of Records** 

Once a transaction is entered in the database and the accounts are updated, the records cannot be altered, because they’re linked to every transaction record that came before them (hence the term “chain”). Various computational algorithms and approaches are deployed to ensure that the recording on the database is permanent, chronologically ordered, and available to all others on the network.

**5. Computational Logic** 

The digital nature of the ledger means that blockchain transactions can be tied to computational logic and in essence programmed. So users can set up algorithms and rules that automatically trigger transactions between nodes.


Blockchain network processing works as follows:[[2]](https://github.com/clecap/sector-coop/wiki/reference/#2)

1. New transactions enter into the network in an unconfirmed manner and are broadcast to all nodes.
2. Each processing node independently assembles the transactions into a block.
Each processing node of the miner type finds a proof of work for its assembled block independently and in competition with other miner nodes for incentives. 
3. Each miner's proof of work involves computing a new hash on the assembled transaction block that meets the published difficulty level target for the current computational cycle.
4. When a processing node of the miner type finds a proof of work, it broadcasts the block to all nodes. Finding proof of work is difficult, but verifying the proof of work by all other processing nodes of miner type, once a solution is found, is easy and quick.
5. Processing nodes of miner type accept the block only if all transactions in it are valid and not already spent (not double spent).
6. Processing nodes of miner type express their acceptance of the block by creating the next block in the chain, using the hash of the accepted block as the previous hash. The blockchain continues to lengthen over time.
7. By protocol design, processing nodes of miner type agree on the longest chain as the correct chain to work on to extend the chain. All exception processing events — such as nodes joining the network or departing from the network, or transaction or block broadcasts reaching destinations or getting dropped, or nodes simultaneously broadcasting different versions of a block — get resolved by the P2P network protocol in a robust, tolerant, and decentralized consensus manner.