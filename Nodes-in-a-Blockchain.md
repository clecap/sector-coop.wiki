**What is a Node?**

According to [[4]](https://github.com/clecap/sector-coop/wiki/reference/4), Any device connected to the blockchain can be classified as a node and examples include servers, computers, laptops, online or desktop wallets, and mobile phones. All of the nodes are connected to the blockchain in some way and are constantly updating each other with the latest information being added to the blockchain. Nodes are a critical component of the infrastructure of a blockchain. They act as further validation for the ledger and allow anyone to transparently view transactions or data conducted or held on the network. The core benefits of nodes are to ensure the data being held on the blockchain is valid, secure, and accessible to parties in the blockchain.<br>

**Role of a Node**
1. Validate a new block
1. Store and save the transaction history of a block
1. Update other nodes in the blockchain to ensure all nodes on the blockchain have the latest information

**Types of Nodes**<br>

**1. Full and Super Nodes**

A full node stores all information held on a blockchain and acts as a core server across decentralized blockchain networks. Each block in a blockchain is verified, authenticated, and stored by all the full nodes in a network. Each full node will store a copy of all blockchain transactions which means full nodes are data-heavy and thus requires more advanced computing power and energy. 

![full node](https://github.com/clecap/sector-coop/blob/main/identity-group/sequence-diagram/full%20node.png) <br>
Figure 1: Example of Full Nodes on a Decentralised Blockchain

**Functions of a full node** <br>
a. Validation of signatures in each block transaction: once a new block is being added to a blockchain, a full node inspects each digital signature to authenticate the transaction. A digital signature is usually the private key the sender of a transaction uses to sign each transaction.

b. Key decision enforcer of consensus rules: full nodes have the authority and decision making influence to reject new transactions or blocks. This includes if other nodes on the network have validated the incoming node. Reasons for rejecting newly formed transactions could include incorrectly formatted blocks or a duplication of a transaction (potentially fraudulent transactions).

**2. Light nodes**<br>
Light nodes don't hold a complete history of the blockchain instead they hold a block header that seeks to support and query the validity of the previous transaction. The block header is a detailed summary of a specific block and includes information relating to a particular previous block it is connected to. Information stored in the block header includes the timestamp of the block and a unique identifying number. 
![light node ](https://github.com/clecap/sector-coop/blob/main/identity-group/sequence-diagram/light%20node.png) 

Figure 2: A Network of Full Nodes Linked With Light Nodes

**3. Mining Nodes**<br>
Mining nodes are nodes that create blocks to add to the blockchain. the role of the mining nodes is to complete an action such as finding a unique identifying number that satisfies the current network difficulty.
![minig node ](https://github.com/clecap/sector-coop/blob/main/identity-group/sequence-diagram/mining%20node.png) <br>
Figure 3: Full, Light, and Mining Nodes illustrated on a Blockchain
