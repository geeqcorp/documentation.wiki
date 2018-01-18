# GeeqChain
## A Better Approach to Blockchain

**John P. Conley<sup>[\[1\]](#en1)</sup>**

Version 1.25 - January 2018

## Abstract

We propose a scalable, inexpensive, and computationally light approach to building blockchains called the Catastrophic Dissent Mechanism (CDM). The CDM is based on game theory and economic mechanism design and takes a completely new approach to transaction validation: Proof of Honesty (PoH). The network of validators constructs blocks that contain enough data for users to independently verify that the chain is “honest” in the sense that it contains only valid transactions and that the chain as a whole follows protocol. This permits a system of audits that gives all actors strong incentives to behave honestly, both as individuals, and as members of coalitions who might benefit by compromising the integrity of the blockchain. As a result, the CDM offers users Strategically Provable Security (SPS), in effect, 100% Byzantine Fault Tolerance (BFT). The protocol also allows for the creation of an ecosystem of federated chains that can safely share GeeqCoins and other native tokens, but which can support many different types of internal business logic. This makes GeeqChain suitable for a wide variety of use cases, allows for upgrades and bug fixes without breaking protocol or instituting hard forks, and offers an alternative to Ethereum’s ERC20 standard for startups wishing to create new platforms to take advantage of blockchain’s potential.

### Table of Contents

1. [Introduction](#introduction)
2. [Outstanding Problems with Existing Blockchains](#outstanding_problems)
    * [Security](#security)
    * High Cost
    * Scalability
3. GeeqChain Basics
    * Genesis Blocks
    * Network and Communications
    * An Example of a Consensus Game
4. GeeqChain as a Solution
    * Security
    * Cost
    * Scalability
    * Updating Protocols without Violating Protocol
5. Applications
    * Micropayment Platform
    * General Payment Platform
    * University Student ID Card Cashless Payments
    * Tokenized Trading of Assets
    * Validation of Records and IoT data
    * Generalized Platform for Other Blockchain Startups
6. Conclusion

## <a name="introduction">1. Introduction</a>

Traditional databases are maintained on private servers by central authorities who control access, grant permission to alter, update and delete records, and who are ultimately responsible for the accuracy of the data. Trusting such data is equivalent to trusting in both the honesty and the security competence of the central authority.

Blockchains are append-only, distributed ledgers. No central authority owns or controls the data. Users send requests to write new records to a set of decentralized, often anonymous, nodes<sup>[\[2\]](#en2)</sup> who must come to a consensus on their validity. Once a record is written to a block and committed to the chain, it becomes both immutable and nonrefutable. The cryptographic signatures and recursive hashing of blocks make it impossible to delete, alter, or claim that one never agreed to the contents of a record. If a blockchain is public and transactions are written in cleartext (as they are in Bitcoin), records in the chain can be independently verified by any user who wishes to do so. If copies of the chain are stored in many places, it becomes almost impossible to censor or prevent access to the data it contains.

Blockchains allow agents to cooperate without the need to trust in the honesty or good behavior of one another or any third party. For example, Bitcoin’s transaction protocol ensures that a sender has enough tokens in his account to cover a transfer and, once the transfer is made, the receiver can be secure in the knowledge that it cannot be reversed. Ethereum’s smart contracts permit even more sophisticated interactions between users without the need for mutual trust.<sup>[\[3\]](#en3)</sup>

Unfortunately, the promise that blockchain holds for creating decentralized and trustless ways to share information and improve distributed business processes is limited by several factors. Some approaches (Bitcoin and Ethereum, for example) have high transactions fees that are a consequence of their security models. Others (such as Hyperledger fabric, and Iota’s tangle protocol) have lower transactions costs, but offer lower levels of security, have central points of failure, or depend on some degree of trust in the validators. The ability to scale to large numbers of transactions per second, fix
bugs, and upgrade to better and more flexible protocols is also limited on existing blockchain platforms.

GeeqChain offers a new approach to blockchain based on game theory and economic mechanism design. GeeqChain is secure, cheap, fast, and scalable. It can be implemented with fully anonymous verifying nodes, no centralized points of trust or failure, and any level of encryption and privacy protection desired. The protocol allows the creation of an ecosystem of federated chains that can safely share GeeqCoins, but which can support very different types of internal business logic. This makes GeeqChain suitable for a wide variety of use cases, allows for upgrades and bug fixes without breaking protocol or instituting hard forks, and offers an alternative to Ethereum’s ERC20 standard for startups that wish to create new platforms to take advantage of blockchain’s potential.

## <a name="outstanding_problems">2. Outstanding Problems with Existing Blockchains</a>

Blockchain has the potential to profoundly transform the way we work, transact, and share information. As a technology, however, blockchain is immature and several significant problems need to be solved before this potential can be achieved.

### <a name="security">Security</a>

All the advantages that blockchain offer depend on honest transaction verification and block-writing. Bitcoin and Ethereum use a network of “miners” and a Proof of Work (PoW) protocol to establish the integrity of their ledgers. In the case of Bitcoin, block-writing rewards and transactions fees create incentives for honest behavior. Provided that more than 50% of the miners are moved by these incentives, the chain is difficult to corrupt.<sup>[\[4\]](#en4)</sup> As a result, the Bitcoin protocol is said to have a Byzantine Fault Tolerance (BFT) of 50%<sup>[\[5\]](#en5)</sup>. We discuss the value of BFT as a measure of security in more detail below.

In PoW protocols, nodes are generally run by anonymous agents. The principle of one CPU, one vote, applies. Any agent who is willing to bear the computational cost of trying to mine a block can join the validation network anonymously and as an equal. The hope is that the computational cost deters Sybil attacks in which many “fake” identities are created in order to gain majority control of the validation process. If votes must be paid for with work, then it should be too costly to mount such an attack.

In practice, many Bitcoin and Ethereum nodes are owned by the same real-world agent or are part of mining pools in which hardware may be owned by different agents but which coordinate their efforts and share rewards. Many pools have chosen to self-identify which makes them vulnerable to pressure from state-actors or others. Mining pools are so concentrated at this point that if no more than three were to collude, they could mount a successful 51% attack. In effect, Bitcoin is not validated by thousands of independent nodes but depends instead on the honesty of three or fewer agents. Put another way, if Bitcoin has 10,000 nodes, an attack by only three agents would be successful. In a real sense, this means that the BFT of Bitcoin is only 3/10,000 or .03%.

One must wonder why these pools do not, in fact, merge. In any industry, mergers create market power. For example, if there are four firms selling cellphone service, each making $X per year in profits, the monopoly created by merging all four firms would make more than $4X in profits. At worst, the merged firm could simply proceed as if it was still four separate firms and make exactly $4X. Taking advantage of monopoly pricing or economies of scale, however, would certainly bring profits above $4X. Merging is in the interest of the shareholders of all four firms. In the same way, if three mining pools are each making $X in net profits from mining rewards and transactions fees, the merged pool could make at least $3X by continuing to act as they did before. On the other hand, the merged pool would be able to mount a successful 51% attack and take over the Bitcoin blockchain, gaining whatever additional profits this might entail. The fact that they do not choose to do so must mean that something besides the PoW protocol is keeping them honest. The most likely candidate is the fear that stealing bitcoins would result in a hard fork<sup>[\[6\]](#en6)</sup> that would prevent the merged pool from profiting from their theft. In other words, to the extent that PoW blockchains are trustworthy, it is only because of the belief that “code is law” is a lie. It is in fact the threat to break protocol, not the protocol itself, that keep Bitcoin and Ethereum safe.

Proof of Stake (PoS) is the other main approach to verification. Several banks, for example, might set up a private blockchain in which the members vote on whether a new block is correct and should be added to the chain. Stake can also be established by posting a bond (money, tokens, work, provision of resources such as storage or bandwidth, participation in network activities, etc.) and voting power is then distributed in proportion to the stake. It is possible to allow free entry of anonymous validators in these cases.<sup>[\[7\]](#en7)</sup> Depending on the implementation, PoS approaches are both cheaper and more scalable than PoW. Unfortunately, PoS depends on the majority of stakeholders behaving honestly. The number of voting stakeholders (tens or hundreds) is typically much smaller than the number of validating nodes (tens of thousands) used by PoW blockchains. This makes collusion by validators much more likely and so it is not clear how much confidence a claim of 50% BFT should give us.<sup>[\[8\]](#en8)</sup>

For example, in a private blockchain created for a small group of banks, it is seen as unlikely that any of them would sacrifice their reputations in order to falsely verify transactions. It is seen as even more unlikely that 5 out of 8, or 26 out of 50, would simultaneously become dishonest.<sup>[\[9\]](#en9)</sup> There are two problems with this. First, as above, if the identity of the validators is known, they can be pressured by state-actors to break validation protocol in support of legal judgments or state policy. Second, it may very well happen that several banks merge or find they are in financial difficulty at the same time<sup>[\[10\]](#en10)</sup> It is not hard to imagine the possibility of collusion by a majority of validators in such a case.

Even if stake-holders are numerous and anonymous, we run into the same concentration problem that we see in PoW protocols. If the profit a validator gets from posting a bond is worth it, why not post the same stake under many identities? At worst, each identity makes enough profit to pay for the cost of posting the bond. Creating enough identities to gain the majority of the total voting stake makes it possible for a single real-world agent to take over the blockchain. Again, it is only the threat of out-of-protocol actions that creates a disincentive to make such an attempt.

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

<a name="en4">\[4\]</a> More accurately, if miners controlling more than 50% of the network’s hashing power are honest, then the chain is difficult to hijack. If more than half are dishonest, they will end up writing the majority of the blocks and this gives dishonest miners effective control over what the blocks contain (and the ability to create the longest, and therefore, the only valid chain under Bitcoin protocol). This is called a “51% attack”.

<a name="en5">\[5\]</a> However, Eyal and Sirer (2014) describe a type of coordinated attack by miners holding only 25% of Bitcoin’s hashing power that can compromise the blockchain implying that Bitcoin is only 25% BFT.

<a name="en6">\[6\]</a> In this case, the “hard fork” would involve breaking protocol and ignoring the “validated” blocks containing transactions that were judged as stealing coins. New blocks would be added starting from the last “honest” block. More generally, a hard fork takes place when part of a group decides to take a project in a new direction starting from the existing code base, dataset, or other IP. This is usually because the group has a different vision of the best path forward. Hard forks are especially problematic in context of blockchain because it breaks the rule that “code is law” by creating a fork with new laws and protocols. Even if the motivations are pure, if you can break the law for good, you can break the law for bad. Hard forks are very corrosive to the trustless, anonymous, distributed nature of blockchain. See footnote 23 for some additional discussion.

<a name="en7">\[7\]</a> There are also many hybrid approaches that use combinations of PoW and PoS or even more complicated means of choosing agents to verify transactions.

<a name="en8">\[8\]</a> If a fixed set of stakeholders validate a blockchain, then honest behavior depends on the incentive structure faced by these specific agents. For example, one might be confident that the reputational damage of dishonest behavior would be enough to make Bank of America or Deutsche Bank behave correctly. When voting stakeholders can choose actions that affect their voting power, however, dishonest agents, who have the most to gain from subverting the blockchain, have the greatest incentive to expend the effort required. Thus, protocols that use escrowed tokens or Proof of Effort of some kind may end up systematically choosing dishonest validators. BFT loses its meaning as a measure of security in such cases.

<a name="en9">\[9\]</a> Of course, Proof of Stake begs the question of why a blockchain is needed at all. If a group of firms mutually trust one another, why is there a need to create an immutable record validated by a complicated PoS algorithm?

<a name="en10">\[10\]</a> Since all the participating banks are in the same sector, their economic fortunes are highly correlated. In a recession or financial crisis, all banks are likely to be under financial pressure, the threat of bankruptcy, and the possibility of being taken over by the federal reserve. It would not be at all surprising if a financial crisis, such as the one that began in 2007, were to result in five out of eight banks in a PoS blockchain being placed under federal supervision or forced to merge. Bank officers might be willing to take desperate measures to survive. The threat of a lost reputation is not much of a deterrent to a bank or any firm facing extinction.
