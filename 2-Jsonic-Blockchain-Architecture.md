
![jsonic-blockchain-architecture-overview-of-jsonic-components](https://github.com/protosphinx/jsonic/assets/133899485/a7f057b2-c3f0-430a-af95-f0f75a247802)
[Source](https://excalidraw.com/#json=psPlO7X-BKZgDidcP7wDN,ILRgG96IxHfiuFEtBrzuKg)

## Overview of Jsonic Components

The Jsonic blockchain architecture is designed to deliver a scalable, efficient, and secure solution for various business applications. Its innovative structure consists of a main-chain and multiple side-chains.
On the Jsonic platform, businesses assume pseudonymous identity and record their business transactions on-chain within the network. Pseudonymous identity allows companies to make their business activities public without disclosing their real identity. This serves as a mechanism to publicly validate business transactions in a pseudonymous manner. This allows a company to gain benefits in ways similar to public listing on a stock exchange.

### Definitions and Abbreviations
**JVM**: JVM, which stands for Jsonic Virtual Machine, is an active instance of the Jsonic application running on each user device. The JVM acts as a virtual environment where smart contracts are executed, data is processed, and calculations take place.

**Node**: A node refers to an electronic device that is connected to the Jsonic network and runs the JVM. This can include devices such as mobile phones, tablets, computers, or any hardware capable of connecting to the internet and running the JVM.

**DAO**: DAO, short for Decentralized Autonomous Organization, represents a business entity within the Jsonic network. A DAO consists of a group of nodes that serve the business and maintain its on-chain data.

**User:** A user is an individual who is a member of the Jsonic network. To be a user, one must be a member of at least one DAO, although it is possible to be part of multiple DAOs.

**Transaction:** A transaction refers to a business transaction among one or more DAOs involving one of the supported transaction types, which currently include invoices and payments.

**Heartbeat**: A fixed time interval, at which each JVM instance i.e. each node confirms its liveness to the network.

**Solstice**: Solstice serves as an analogy to the end of a financial year in the real world. It occurs at a specific interval that is a fixed multiple of the Heartbeat. This fixed multiple is referred to as the frequency, and Solstice represents the point in time when a block is added to the main-chain.

**Materiality**: Materiality represents a percentage of the total value of existing transactions on a side-chain. When a set of new transactions exceeds this Materiality threshold in terms of value, a block is added to the side-chain.

**POT**: The Proof of Transaction, in short POT, mechanism checks whether a transaction recorded on-chain by a DAO is well-formed and complete.

**Adrenaline**: Adrenaline serves as a measure of the speed of the heartbeat. With a higher number of participants, there is an increase in incoming transactions per Heartbeat. Consequently, a larger volume of transactions necessitates a dose of Adrenaline (an increment in value), leading to a reduction in the value of the Heartbeat interval. This adjustment ensures that the number of transactions processed per Heartbeat remains consistent.

**Anxiety**: Anxiety represents the proportion of invalid or incomplete transactions recorded by the DAOs on their chains. The Anxiety value falls within the open interval (0,1), where a lower value indicates a healthier state of the ecosystem. For instance, if DAO1 logs a transaction with DAO2, but DAO2 does not recognize the transaction, it contributes to an increase in improper transactions within a Heartbeat, subsequently raising the Anxiety level.

IRL: IRL (in real life) is an abbreviation used to explain when a person is speaking about something real and outside the digital world of communication, gaming or virtual reality.

## DAO

DAO is standard for d…. The way Jsonic interprets DAO is - that it treats DAO an on-chain equivalent of a IRL business. A company becomes a DAO by signing up on the network. Individuals are not allowed to become DAO. (#TODO How to verify that a DAO is a company, not individual?) ~~They can get their real identity linked with their pseudonymous identity as DAO, by performing an optional KYC. The real identity of a DAO is kept confidential by Jsonic. A KYC verified DAO can disclose their real identity to some DAOs on the network.~~

The Jsonic network is an on-chain reflection of real world business. A DAO records transactions with other DAOs in the network.

#TODO Can only transact between DAO. Shareholders etc, directors, declare base assets like DAO MOA etc smart contract which is a reflxn of real wrld busines AOA and shareholding agmt can reflect as smart contract between DAO members.

## Side-chains

A dedicated blockchain based ledger is maintained for each DAO, aka a side-chain of the DAO. DAO can log its transactions into the network which are recorded on the side-chain.

Side-chains are responsible for processing and validating transactions and smart contracts related specifically to their respective DAOs. This distributed approach enables each DAO to maintain a decentralized and secure ledger of its transactions while simultaneously reducing the computational load on the main-chain.

A side-chain is an on-chain representation of a business’ Balance Sheet. Additionally, the side-chain contains all contracts like AOA, Shareholder’s register, Ledger etc. The Jsonic platform replicates the role of Journal Entries through invoicing.

As far as other aspects of a business such as payroll, inventory, supply chain etc; are concerned, for simplicity the platform has only taken invoicing currently but DAOs are free to put any type of and any amount of company data on-chain. Unsupported transactions are stored on-chain but not considered during incentivization of the DAOs.

At each Solstice, a side-chain transfers the on-chain data, in a meaningful and useful compact structure, to the main-chain just like a business does at the end of a financial year to close their account balances.

In exchange of the data transferred by a side-chain to the main-chain, the main-chain issues some amount of token to the side-chain i.e. to the owner DAO as reward. New tokens are minted to issue to the DAOs at Solstice during data sync from side-chain to the main-chain. The DAO valuation method (explained in section 4.2) is used to decide the amount of the token to be issued to each DAO.

A DAO keeps recording new transactions into the system at any point of time. Incoming transactions are accumulated until the combined value of the transactions reach a certain value, which is determined using Materiality. The Jsonic system weighs the value of new transactions against the total value of existing transactions on the side-chain of the DAO. To weigh the value of incoming transactions, the value of new transactions is compared with the materiality indicator Materiality. A new block is generated on the side-chain when the combined value of a set of transactions reaches the value of Materiality, and the transactions are added into the block.

A block takes as input, the output balances from the previous block, adjusts the balances according to new transactions, and produces the updated set of balances as output. This output becomes the input for the next block. Thus a chain of balances gets generated block by block on the side-chain, which serves as the ledger/proof of the history of balances.

In the architecture diagram above, the Jsonic main-chain is depicted in the middle, connecting to individual DAO side-chains above and below. This visual representation highlights the hierarchical structure of the Jsonic blockchain, with the main-chain acting as the central point for data exchange and aggregation among DAO side-chains.

### Side-chains for DAO Ledger, Balance Sheet and P/L

Side-chains play a crucial role in the Jsonic blockchain architecture by providing dedicated and isolated environments for each DAO to maintain their balance sheets and conduct transactions. These side-chains operate independently, enabling each DAO to manage its financial records and execute smart contracts without impacting the performance of the main-chain. The side-chain structure ensures scalability and prevents network congestion caused by the increasing number of transactions and smart contracts among DAOs.

To ensure consistency and accuracy within the Jsonic ecosystem, the main-chain periodically synchronizes with individual side-chains at Solstice. This synchronization process involves aggregating the latest balance data from each side-chain and updating the global snapshot of the main-chain accordingly. By doing so, the main-chain provides a transparent and verifiable financial overview of the entire Jsonic ecosystem, while preserving the efficiency and high-throughput capabilities of the main-chain.

In addition to their role in maintaining balance sheets and conducting transactions, side-chains also facilitate cross-DAO transactions. This functionality allows for seamless and secure interactions between different DAOs, promoting collaboration and interoperability within the Jsonic network. The isolated nature of side-chains ensures that the transactions and smart contracts executed within a specific DAO remain independent, while still benefiting from the broader ecosystem's security and infrastructure.

Overall, the integration of side-chains into the Jsonic blockchain architecture enhances scalability, preserves performance, and enables seamless cross-DAO transactions, creating a robust and efficient platform for decentralized business operations.

## Main-chain

The main-chain is the Jsonic blockchain, connecting individual DAO side-chains. It’s responsible for aggregating and reconciling balances of individual DAO side-chains. It provides a global snapshot of the Jsonic ecosystem's financial state at predetermined time intervals (definition of Solstice in section 2.1.1). This periodic consolidation of data ensures that the main-chain remains efficient, lightweight, and capable of handling high transaction throughput.

At every Solstice, the opening and closing balances, SOA and Transactions of all side-chains are collected and put under a new block on the main-chain. This is analogous to closing the balance sheet of a business at the end of a financial year.

In order to facilitate efficient data propagation across the network, Jsonic employs a sharding technique similar to Ethereum's approach. This allows for parallel processing of transactions and smart contracts, significantly improving the network's overall performance and scalability. Moreover, Jsonic's main-chain incorporates a parallel smart contract execution model, enabling simultaneous execution of multiple smart contracts without causing bottlenecks. This is crucial in ensuring that the system can handle the demands of a growing ecosystem of interconnected DAOs and their transactions.

## Jsonic Proof of Transaction (POT) Mechanism

Jsonic's POT mechanism is inspired by real-world financial auditing practices and is designed to efficiently validate business transactions. The POT mechanism ensures the accuracy and security of these transactions by employing methods such as matching among participating DAOs, monitoring of sequential transaction IDs, and verification of digital signatures.

Let’s consider an example of an invoice sent by DAO1 to DAO2. This transaction is deemed complete if payment is made by DAO2 against the invoice. The system records this transaction on the side-chain of both the DAOs and checks the transaction in accordance with the applicable smart contract (#TODO - Need to confirm). This is classified as a matched transaction where both parties (DAO1 and DAO2) agree to the transaction.

Jsonic allows unmatched transactions too, between DAO1 and DAO2. Any unmatched transaction is put on the side-chain of DAO1 too, without it appearing on the side-chain of DAO2. However the Jsonic’s DAO valuation method (explained in section 4.2) won’t consider the unmatched transactions.

## Jsonic Virtual Machine (JVM)

The Jsonic Virtual Machine (JVM) serves as the distributed computing infrastructure powering the Jsonic ecosystem. It functions as an instance of Jsonic running on each device connected to the network, and serves as the sole means of interacting with the Jsonic ecosystem. To effect changes within the network, every node must install and run the JVM. DAOs provide instructions to the JVM in the form of commands or smart contracts, which it validates and executes to make on-chain modifications.

Additionally, the JVM handles the broadcasting and subscribing to distributed changes across the network. Whenever a node makes a change on its DAO's side-chain, the JVM on that node broadcasts the change to all nodes that are members of the DAO (i.e., members of the same company). This ensures that all nodes can receive the new changes and remain synchronized with each other. Typically, there are two DAOs involved in a transaction, and the JVM broadcasts the transaction event to the members of the second DAO as well.

In the event of a change occurring on the main-chain, the acting node notifies the JVM running on all nodes, prompting them to synchronize with the latest state of the main-chain.

The JVM enables the execution of smart contracts and the verification of transactions across the network. Through the use of the Global Heartbeat mechanism, the JVM optimizes resource usage and reduces computational overhead, ensuring efficient operation of decentralized applications and services.

In summary, Jsonic's blockchain architecture has been designed to provide a scalable, efficient, and secure platform for various business applications. Its innovative structure, which encompasses a main-chain and multiple side-chains, along with the POT mechanism and the JVM, ensures that the Jsonic ecosystem can meet the demands of the Web3 era while overcoming the limitations of traditional blockchain systems.
