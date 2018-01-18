# GeeqChain
## A Better Approach to Blockchain

**John P. Conley<sup>[\[1\]](#en1)</sup>**

Version 1.25
January 2018

## Abstract

We propose a scalable, inexpensive, and computationally light approach to building blockchains called the Catastrophic Dissent Mechanism (CDM). The CDM is based on game theory and economic mechanism design and takes a completely new approach to transaction validation: Proof of Honesty (PoH). The network of validators constructs blocks that contain enough data for users to independently verify that the chain is “honest” in the sense that it contains only valid transactions and that the chain as a whole follows protocol. This permits a system of audits that gives all actors strong incentives to behave honestly, both as individuals, and as members of coalitions who might benefit by compromising the integrity of the blockchain. As a result, the CDM offers users Strategically Provable Security (SPS), in effect, 100% Byzantine Fault Tolerance (BFT). The protocol also allows for the creation of an ecosystem of federated chains that can safely share GeeqCoins and other native tokens, but which can support many different types of internal business logic. This makes GeeqChain suitable for a wide variety of use cases, allows for upgrades and bug fixes without breaking protocol or instituting hard forks, and offers an alternative to Ethereum’s ERC20 standard for startups wishing to create new platforms to take advantage of blockchain’s potential.

### Table of Contents

1. [Introduction](#introduction)
2. Outstanding Problems with Existing Blockchains
    1. Security
    2. High Cost
    3. Scalability
3. GeeqChain Basics
    1. Genesis Blocks
    2. Network and Communications
    3. An Example of a Consensus Game
4. GeeqChain as a Solution
    1. Security
    2. Cost
    3. Scalability
    4. Updating Protocols without Violating Protocol
5. Applications
    1. Micropayment Platform
    2. General Payment Platform
    3. University Student ID Card Cashless Payments
    4. Tokenized Trading of Assets
    5. Validation of Records and IoT data
    6. Generalized Platform for Other Blockchain Startups
6. Conclusion

## <a name="introduction">1. Introduction</a>

Traditional databases are maintained on private servers by central authorities who control access, grant permission to alter, update and delete records, and who are ultimately responsible for the accuracy of the data. Trusting such data is equivalent to trusting in both the honesty and the security competence of the central authority.

Blockchains are append-only, distributed ledgers. No central authority owns or controls the data. Users send requests to write new records to a set of decentralized, often anonymous, nodes<sup>[\[2\]](#en2)</sup> who must come to a consensus on their validity. Once a record is written to a block and committed to the chain, it becomes both immutable and nonrefutable. The cryptographic signatures and recursive hashing of blocks make it impossible to delete, alter, or claim that one never agreed to the contents of a record. If a blockchain is public and transactions are written in cleartext (as they are in Bitcoin), records in the chain can be independently verified by any user who wishes to do so. If copies of the chain are stored in many places, it becomes almost impossible to censor or prevent access to the data it contains.

Blockchains allow agents to cooperate without the need to trust in the honesty or good behavior of one another or any third party. For example, Bitcoin’s transaction protocol ensures that a sender has enough tokens in his account to cover a transfer and, once the transfer is made, the receiver can be secure in the knowledge that it cannot be reversed. Ethereum’s smart contracts permit even more sophisticated interactions between users without the need for mutual trust.<sup>[\[3\]](#en3)</sup>

Unfortunately, the promise that blockchain holds for creating decentralized and trustless ways to share information and improve distributed business processes is limited by several factors. Some approaches (Bitcoin and Ethereum, for example) have high transactions fees that are a consequence of their security models. Others (such as Hyperledger fabric, and Iota’s tangle protocol) have lower transactions costs, but offer lower levels of security, have central points of failure, or depend on some degree of trust in the validators. The ability to scale to large numbers of transactions per second, fix
bugs, and upgrade to better and more flexible protocols is also limited on existing blockchain platforms.

GeeqChain offers a new approach to blockchain based on game theory and economic mechanism design. GeeqChain is secure, cheap, fast, and scalable. It can be implemented with fully anonymous verifying nodes, no centralized points of trust or failure, and any level of encryption and privacy protection desired. The protocol allows the creation of an ecosystem of federated chains that can safely share GeeqCoins, but which can support very different types of internal business logic. This makes GeeqChain suitable for a wide variety of use cases, allows for upgrades and bug fixes without breaking protocol or instituting hard forks, and offers an alternative to Ethereum’s ERC20 standard for startups that wish to create new platforms to take advantage of blockchain’s potential.

### References

Cachin, C. and M. Vukolic (2017) “Blockchain Consensus Protocols in the Wild” ArXiv e-prints, http://adsabs.harvard.edu/abs/2017arXiv170701873C

Eyal, I and E. G. Sirer (2014) “Majority is not enough: Bitcoin mining is vulnerable” In Financial Cryptography and Data Security 18th International Conference, FC 2014, pages 436–454

Gou, S, (2017) “Cypherium: A Scalable and Permissionless Smart Contract Platform”, Draft v1.0. www.cypherium.io/wpcontent/uploads/2017/03/cypherium_whitepaper.pdf

Zheng, Z., S. Xie, H.-N. Dai, and H. Wang (2017). “Blockchain Challenges and Opportunities: A Survey” International Journal of Electric and Hybrid Vehicles, pp. 1–23.

### Endnotes

<a name="en1">\[1\]</a> I would like to thank Stephanie So of Vanderbilt University for her contributions in developing
the ideas in this paper, Ric Asselstine of Terepac Corporation for his vision and work to
bring these ideas into reality, and Yorke Rhodes of Microsoft for turning my attention to
blockchain and cryptocurrencies in the first place.

<a name="en2">\[2\]</a> Nodes are computers on a network that participate in validating transactions and writing blocks of transactions to the chain. Depending on the blockchain and approach to validation, nodes are called miners, stakeholders, delegates, or voters, among other terms. Humans (who we call agents) own these computers and make them available to the network. One agent may be the owner of several nodes, or may simply be a user who makes transactions on the blockchain but does not provide validation services.

<a name="en3">\[3\]</a> It should be noted, however, that the Ethereum smart contracts have also led to a number of significant security issues. For example, on June 17, 2016, a coding error in the smart contract supporting the DAO resulted in a theft of 3.4M ETH worth $53M. More recently (November 6, 2017), a coding error in the Ethereum smart contract supporting Parity’s multi-signature cryptocurrency wallets locked up accounts holding over 500k ETH worth over $150M.
