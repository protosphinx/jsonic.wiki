
![3.0 Jsonic Ecosystem Components and Proof of Transaction (POT) Validation Diagram](https://raw.githubusercontent.com/protosphinx/jsonic/main/assets/whitepaper/diagram-jsonic-ecosystem.png)
[Source](https://excalidraw.com/#json=0c9SNBdkk_IOVykNjQL0U,c73LPoR0m8RcsaFOzZS65w)

The diagram illustrates the Jsonic ecosystem, featuring various components. At the center of the diagram is the Jsonic Virtual Machine (JVM), also known as the Jsonic Network. This network comprises three DAOs: D1, D2, and D3. Each DAO is associated with a corresponding side-chain, which is responsible for recording transactions and maintaining the balance sheet specific to that DAO. Alongside the side-chains, there is a main-chain that periodically captures snapshots of the balance sheets from all three side-chains.

Within the network, there are three users, represented by computer devices. User U1 is a member of D1 and D3, U2 belongs to D2, and U3 is part of D3. All users in the network remain synchronized with both the side-chains and the main-chain. However, each user can only add transactions to the side-chains associated with their respective DAOs. For instance, U1 can log a transaction executed by either D1 or D3. If U1 logs a transaction between D1 and another DAO, let's say Dn, the transaction will be recorded on the side-chain SD3 in the subsequent block, and the balance sheet of D3 will be updated accordingly. When the next block is added to the main-chain, the updated balance sheet will be captured.

In summary, the diagram showcases the Jsonic ecosystem's components. It demonstrates the relationship between the Jsonic Virtual Machine (JVM), the main-chain, side-chains, and the DAOs. Users are assigned to specific DAOs and can only add transactions to their associated side-chains. This architecture ensures synchronization across the network, maintaining accurate and up-to-date balance sheets for each DAO.

## Overview of Jsonic Ecosystem Components

The Jsonic ecosystem consists of several key components, including the main-chain, side-chains and the Jsonic Virtual Machine (JVM). These components work together to create a scalable, efficient, and secure platform for various business applications.

## DAOs and Nodes

A DAO is a business entity that is part of the Jsonic network. Every electronic user device connected with the Jsonic network is a node, and can be part of one or more DAOs. Multiple nodes may be part of a single DAO and record data on-chain for the DAO. Thus there’s a many-to-many relationship between DAO and node.

## Side-chains

Side-chains are owned by DAOs and each DAO has its own side-chain. A DAO logs its business transactions on its side-chain. A transaction may come on the side-chain from a smart contract’s execution as well. A block is created on the side-chain when the value of the new transactions exceeds a threshold determined by the materiality parameter set by the network. Materiality for a side-chain depends on the number of transactions recorded by the owner DAO previously.

Transactions under each block of side-chain are converted into a Merkle tree and the Merkle root is kept on-chain under the block header. The balance sheet of the DAO is also maintained on each block. The balance sheet for the current block is calculated by making adjustments in the previous block’s balances, based on the transactions in the current block. The balance sheet’s state is also hashed and the hash is kept on-chain under block header.

### Side-chain block structure

![3.4 Side Chain Block Structure Diagram]](https://raw.githubusercontent.com/protosphinx/jsonic/main/assets/whitepaper/diagram-side-chain-block-structure.png)

Following information is part a side-chain block:

- **Block Header**

  - Slot: The slot number in the side-chain where the block is included. It’s calculated by combining the previous slot number and the number of Heartbeats since the previous block was added.

  - Parent Slot: The slot number of the previous block.

  - Block Height: The height of the block in the blockchain i.e. the position of the block within the sequence of blocks. Height is 0 for genesys block, and gets incremented by 1 for each subsequent block.

  - State Root Hash: The Merkle root hash of the side-chain state i.e. Balance Sheet, after processing all the transactions in the block.

  - Transaction Root Hash: The Merkle root hash of the transactions included in the block.

  - Timestamp: The timestamp indicating when the block was created.

  - Block Hash: The hash of the block header.

  - Previous Block Hash: The hash of the previous block's header.

  - Block Signature: The cryptographic signature of the block, produced by the block producer DAO who created the block. It helps ensure the authenticity and integrity of the block.

- **Transactions**

  - List of Transactions: The actual transactions included in the block. Each transaction represents an action, operation, or smart contract interactions on-chain.

- **State**

  - Balance Sheet: The balance sheet of the DAO as the time of block creation. The current state of the balance sheet is calculated from the previous balance sheet  after adjusting the balances as per the transactions made side last block.

## Main-Chain

The main-chain adds a new block at the fixed Solstice interval. Solstice interval value is a function of Heartbeat and Adrenaline. For example, when there are a low number of DAOs, there’d be a low number of transactions logged per heartbeat. In such a case of low throughput, the Solstice interval can be a large value such as a fiscal year quarter. However as the number of DAOs increase, so does the number of transactions logged per heartbeat. Therefore it’s sensible to make the Solstice interval lower and add blocks more often so that the snapshot is captured frequently. This would result in a low number of transactions captured in each snapshot, thus there'd be an extensive history of side-chain states available on the main-chain.

At the time of Solstice, hashes of the latest block from all side-chains are converted into another Merkle tree and the Merkle root is calculated. The root of this new Merkle tree is the combination of all transactions within a Solstice period. This single hash becomes the fingerprint of the states of all side-chains at every Solstice. The hash of this Merkle root is put under the header of the main-chain block that gets added.

Additionally, at Solstice, the transactions recorded by a DAO (let's say D) are converted into a weighted graph where vertices would be the DAO D and all DAOs with whom the DAO transacted since last Solstice. The weight of each transaction is determined with the transaction Relevance Score calculation method (explained in 4.3). If the DAO transaction with another DAO D1 and the total value of the transactions among them is X1, then the weight of the edge between D and D1 would be X1. The graph is stored on an IPFS and shared among all nodes in the network. Being on an IPFS, the distributed graph can be read by any node in the network and the JVM running at the node can run the DAO valuation method (explained in section 4.2) with the graph. This way any random node can be chosen to run the DAO valuation method and to evaluate the total amount of token to be minted, and the amount of token to be rewarded to each DAO. Information of the newly minted token is stored under the main-chain block to keep history of the token minting.

### Main-chain block structure

Following information is part a main-chain block:

- **Block Header**

  - Slot: The slot number in the blockchain where the block is included. It’s calculated by combining the previous slot number and the number of Heartbeats since the previous block was added.

  - Parent Slot: The slot number of the previous block.

  - Block Height: The height of the block in the blockchain i.e. the position of the block within the sequence of blocks. Height is 0 for genesys block, and gets incremented by 1 for each subsequent block.

  - Record Root Hash: The Merkle root hash of the records included in the block.

  - Timestamp: The timestamp indicating when the block was created.

  - Block Hash: The hash of the block header.

  - Previous Block Hash: The hash of the previous block's header.

  - Block Signature: The cryptographic signature of the block, produced by the block producer or validator who created the block. It helps ensure the authenticity and integrity of the block.

- **Records**

  - Records: Each record is either the hash of a side-chain’s latest block at the time of block creation, or a result of smart contract interactions.

- **Rewards**

  - Validator Rewards: The rewards earned by the validators for participating in block production and consensus.

  - DAO Rewards: The rewards earned by the DAOs for contributing to the network by logging their business transactions.

## Jsonic Virtual Machine (JVM)

The Jsonic Virtual Machine (JVM) functions as the distributed computing infrastructure that empowers the Jsonic ecosystem. It enables the verification of transactions and the execution of smart contracts across the network. Running on each node, which refers to a user device, the JVM serves as the gateway for interacting with the Jsonic network. Collaborating with the global heartbeat mechanism, the JVM optimizes resource usage and reduces computational overhead, ensuring the efficient operation of decentralized applications and services. To maintain connectivity with the network, each node must keep the JVM running continuously, as it requires publishing a liveness event at regular Heartbeat intervals.

When a node intends to interact with its side-chain or the main-chain, it communicates instructions to the JVM via manual input or an existing smart contract. The JVM validates these instructions against the current network state and executes them to modify the state of the respective side-chain or main-chain. The resulting modifications are broadcasted by the JVM to allow other nodes running the JVM to listen and verify the changes. Once a certain percentage of recipient nodes confirm the changes, they are added to the respective chain.

The JVM also facilitates the onboarding process for new nodes. A new node can join an existing node or create a new Decentralized Autonomous Organization (DAO). Members of a DAO can invite new members by sharing an invitation link. When the invitee clicks the link, the JVM is installed on their device if not already running. The JVM then collects the invitee's profile information, generates a unique ID for the node, and adds it to the DAO. All nodes within the DAO are notified of the new member's presence. Alternatively, individuals can directly download and install the JVM on their devices, and set up their own DAO by providing relevant business information. In this case, the JVM registers a new DAO, establishes a side-chain, adds a genesis block, and broadcasts an event across the network to notify other DAOs about the newly created DAO.

When a user records a new transaction on the network, the JVM running on their device validates the transaction using POT. If the transaction is deemed valid, it is stored in the shared storage (IPFS) of the respective DAO. All transactions within a DAO are stored within this shared storage, accessible to all nodes within the DAO. Due to the presence of signatures on the data, transactions are not viewable by entities outside the DAO. This arrangement ensures that all new transactions, as well as existing on-chain transactions, are visible to each node within the DAO. Nodes within the DAO can raise disputes against recorded transactions. If a majority of nodes dispute a transaction, it is marked as invalid and discarded by the network.

As explained in section 3.2, not every transaction is immediately added to a side-chain block. A block is created on the side-chain only when the weight of new transactions exceeds the Materiality threshold. During the storage of a transaction in the shared storage, the JVM calculates the combined weight by considering the weight of all transactions recorded since the last block creation. If the combined weight exceeds the current Materiality value for the DAO, the JVM of the respective node constructs a block and publishes it to the side-chain. This block is then disseminated to all nodes within the DAO.

During Solstice, the JVM places the latest block from each side-chain into the shared storage (IPFS). Consequently, all nodes on the network gain access to the information within the latest blocks of all side-chains. A random node is elected, based on staked token weightage, to prepare and publish the main-chain block. The elected node's JVM retrieves the side-chain block from the shared storage, runs the DAO valuation method (explained in section 4.2), evaluates the token reward for each DAO, and includes the token distribution data in the block. The node proceeds to create the main-chain block and publishes it across the network. Other nodes in the network verify the main-chain block, and upon receiving approval from the majority of members, the block is added to the main-chain. At this point, the specified amount of tokens is minted and issued to the DAOs.

In conclusion, the components of the Jsonic ecosystem, including nodes, side-chains, the main-chain, and the JVM, collaborate to establish a secure and efficient platform for various business applications. The application of POT validation methods ensures the accuracy of business transactions within the Jsonic ecosystem, solidifying Jsonic's position as a scalable and adaptable solution in the Web3 era.

## Smart Contracts in Jsonic

Jsonic's smart contracts are designed to mimic real-world business transactions, such as invoicing, project management, and payroll processing. The Jsonic platform provides a robust and secure environment for deploying and executing smart contracts, ensuring transaction integrity, anonymity, and verification.

Smart contracts are self-executing agreements with predefined terms and conditions that are implemented on blockchain networks. They are essentially lines of code that automatically execute certain actions or transactions when specific conditions are met. Smart contracts function based on the principle of if-then statements. They contain predefined rules and conditions that specify how the contract will operate. When the specified conditions are met, the contract is automatically executed, and the agreed-upon actions or transactions are carried out.

In the Jsonic network, a smart contract is deployed and stored on the side-chain of the creator DAO. The contract's code, rules, and logic are publicly visible and transparent to all participants in the network. This transparency ensures that the execution of the contract is tamper-proof and cannot be altered by any single entity.

By utilizing smart contracts, the invoicing process becomes more efficient and transparent. Smart contracts can automate the verification of payment status, eliminate the need for manual tracking and reconciliation, and provide a secure and auditable record of the transaction.

## Jsonic Developer Tools and Resources

To support the development and deployment of smart contracts, Jsonic offers a comprehensive suite of developer tools and resources. These tools enable developers to build, test, and deploy smart contracts within the Jsonic ecosystem, facilitating the seamless integration of blockchain-based solutions into business operations.

In this section, we have explored the Jsonic Virtual Machine, the role of smart contracts in the Jsonic ecosystem, and the various use cases for Jsonic's smart contracts. By providing a robust and efficient platform for executing smart contracts, Jsonic aims to revolutionize the way businesses conduct transactions in the Web3 era.
