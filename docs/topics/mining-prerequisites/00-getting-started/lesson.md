---
title: Mining Prerequisites Workshop
last_updated: 2026-01-04
difficulty: beginner
duration: 90m
---

> 📅 **Looking for date/time/location?**
> See the current [Event Page](./index.md)

![Mining Prerequisites Title](slides/slide-01.png)

# Mining Prerequisites · Getting Started

**Audience:** Beginner

**Duration:** 90 min

**Outcomes:** By the end, students will:

* Understand why learning about Bitcoin's technical fundamentals builds conviction
* Comprehend the mempool and how transactions wait for confirmation
* Master hashing, SHA-256, and how it creates unforgeable digital fingerprints
* Understand nonces and their role in mining
* Learn Merkle trees and how they efficiently summarize transaction data
* Understand block headers and all their components
* Comprehend how blocks link together to form the blockchain
* Understand difficulty targets and how they adjust mining difficulty
* Master proof of work and why it's the breakthrough that makes Bitcoin work

## Abstract

Understanding Bitcoin's mining prerequisites is essential to grasping how the network achieves decentralized consensus without a trusted third party. This workshop covers the foundational concepts that make Bitcoin mining possible: from the mempool where transactions wait, to hashing functions that create unforgeable fingerprints, to Merkle trees that efficiently summarize data, to the proof of work algorithm that secures the network. By understanding these building blocks, you'll comprehend why Bitcoin is a trustless, censorship-resistant monetary system secured by energy rather than authority.

---

## Why Learn About Bitcoin?

![Why Learn Bitcoin](slides/slide-02.png)

You don't need to understand the physics of a combustion engine to run a car. No one really cares how credit cards work, or how banks move money around through the offshore shadow banking system, currency swap lines, and repo markets—it's all finance technical jargon that doesn't affect anyone's life.

**So why learn about Bitcoin at all?**

To use Bitcoin, you *shouldn't have to know how it works*. But because Bitcoin is so new and makes such large claims, you should be skeptical! **Don't trust, verify!**

Understanding 'what goes on under the hood' is necessary to have the conviction to use Bitcoin as an early adopter:
- If you're investing in anything you should know how it works - what are the fundamentals that make it a good or bad technology
- Bitcoin is so magical and different—learning the technical side actually makes you MORE confident in its abilities
- We must understand Bitcoin so we can pass it down to the next generation

---

## Bitcoin's Technical Components

![Bitcoin Technical Components](slides/slide-03.png)

There's a lot on the technical side of Bitcoin—don't worry if it doesn't all make sense at first.

**Key Components:**
- **Proof of Work (PoW)** - Bitcoin's consensus protocol
- **Cryptographic time-stamps** - Transactions being verified and added to the blockchain (aka timechain)
- **Blockchain/Public Transaction Record** - Only one of the main components
- **Difficulty Adjustment**
- **Public & Private Key Cryptography**
- **Digital Signatures**
- **Hash Functions and Merkle Trees**
- **The Halvening** - Block subsidy halvening
- **Peer to Peer Network Architecture**
- **Nodes**
- **Transaction Broadcasting and the Mempool**
- **The Bitcoin Protocol (Network)**

### Bitcoin as a Time Chain

The most important concept is that Bitcoin is a **time chain**.

> "In this paper, we propose a solution to the double-spending problem using a peer-to-peer distributed timestamp server to generate computational proof of the chronological order of transactions."
> — Satoshi Nakamoto (2009)

---

## Course Overview: Topics We'll Cover

![Course Overview](slides/slide-04.png)

### Bitcoin Network Concepts:
- Open source software
- The Bitcoin Protocol
- The Peer to Peer network

### Transactions:
- UTXO's
- Public/Private Key Cryptography

### Mining Prerequisites:
- The Mempool
- Blocks
- Hashing/SHA256
- Nonces
- Merkle Trees
- Block headers
- Linking blocks into a chain
- Cryptographic Time Stamping
- Hexadecimal format

### Bitcoin Mining:
- Difficulty target
- Proof of work
- Mining Pools
- Chain verification
- Orphan chains and chain splits
- Block reward
- Nakamoto consensus
- 51% Attacks
- Nash Equilibrium
- How mining secures the network

### Monetary Policy Concepts:
- Difficulty adjustment
- Halving and Block Subsidy

![Mining Prerequisites Focus](slides/slide-05.png)

---

## The Mempool

![Transition](slides/slide-06.png)

### What is the Mempool?

![Mempool Explained](slides/slide-07.png)

The mempool is just a **big waiting room for transactions**.

Transactions aren't instantly settled after they are proved as valid by the network—they go into this big pool to wait for confirmation.

### Why Have a Mempool?

A good reason for this is if you try to double spend, and a node on one side of the world doesn't see it in time. Even though a transaction might be valid, the mining process determines consensus and the order of transactions.

**Resources:**

![Mempool Space](slides/slide-08.png)

- **Mempool Explorer:** [https://mempool.space/](https://mempool.space/)

![Mempool Visualization 1](slides/slide-09.png)

![Mempool Visualization 2](slides/slide-10.png)

![BitFeed Live](slides/slide-11.png)

- **Live Transaction Feed:** [https://bitfeed.live/](https://bitfeed.live/)

---

## Blocks and Block Structure

![Block Structure](slides/slide-12.png)

Transactions also include markers like:
- Block size
- Transaction count
- Block header (covered in more detail below)

---

![Transition](slides/slide-13.png)

## Hexadecimal Format

![Hexadecimal](slides/slide-14.png)

**What is Hexadecimal?**

Hexadecimal, or hex for short, is a base-16 numeral system that uses sixteen symbols: **0-9 and A-F**, where A represents 10 and F represents 15.

**Why Use Hex?**
- Commonly used in computing as a more compact way to represent binary data
- Each hex digit corresponds to four binary bits
- This turns a 256-bit binary number into only 64 digits (4 bits for each hex)

![Hex Example](slides/slide-15.png)

---

## Hashing and SHA-256

### The Importance of Verification

![Verification Example 1](slides/slide-16.png)

Now that we understand what hashing is, where does it come into play? Why is it so important in Bitcoin?

**Exercise:** Can someone verify that these two simple sentences are the same?

**The Challenge:**

![Verification Example 2 - Whitepaper](slides/slide-17.png)

- Try verifying if two copies of the Satoshi whitepaper are the same
- One from bitcoin.com (a legacy Bitcoin Cash and shitcoiner website)
- One from bitcoin.org (the domain that Satoshi established)

How do you verify if information is in consensus?

**Another Example:** What about these two transactions? How would you verify if they're identical?

![Verification Example 3 - Transactions](slides/slide-18.png)

The point is that this is extremely important information, but it's very hard to easily verify. When we're talking about money and transactions, it's crucial.

### What is Hashing?

![Hashing Definition](slides/slide-19.png)

**Hashing turns data into a fixed-length digital fingerprint that can't be reversed, and it powers mining's proof of work algorithm.**

![Hash Visualization 1](slides/slide-20.png)

![Hash Visualization 2](slides/slide-21.png)

**Interactive Demo:** [https://andersbrownworth.com/blockchain/hash](https://andersbrownworth.com/blockchain/hash)

![Hash Demo](slides/slide-22.png)

**Try It:**
- Type in: "The quick brown fox jumped over the lazy dog"
- We can even hash larger things, like the first 1k digits of pi
- We can quickly see if the results are different, or if the results are the same

---

## Nonces

![Nonces Explained](slides/slide-23.png)

### What is a Nonce?

The nonce is a **spare field at the end of the block header used for mining**.

**Nonce** is an abbreviation of "**number used once**."

Another way to think of it is the "**mining field**".

### How Nonces Work

As you saw in the hash example, as you change the data slightly, it produces a whole new hash. The nonce is used to change the data slightly of all of the transactions in the block, with the goal of producing a hash below the difficulty target.

![Nonce Demo](slides/slide-24.png)

**Interactive Demo:** The easiest way to understand its purpose is to adjust the nonce in a block header to see how it affects the block hash.

![Block Demo](slides/slide-25.png)

[https://andersbrownworth.com/blockchain/block](https://andersbrownworth.com/blockchain/block)

---

![Transition](slides/slide-26.png)

## Merkle Trees

### Combining Hashes

![Merkle Trees Introduction](slides/slide-27.png)

One of the cool parts about hashing is that you can **combine and hash 'hashes' themselves**!

You can make a tree of hashes:
- Combining data
- Hashing that
- Then combining more data and hashing that

Taking lots of different transactions and squishing them all together into one big master hash called the **merkle root**.

### What is a Merkle Tree?

![Merkle Tree Definition](slides/slide-28.png)

A Merkle tree is a data structure used for **efficiently summarizing and verifying the integrity of large sets of data**.

The "Tree" is upside down, with the **root at the top** and the **leaves at the bottom**.

### Try It Yourself

![Merkle Tree Demo](slides/slide-29.png)

**Interactive Demo:** [https://andersbrownworth.com/blockchain/hash](https://andersbrownworth.com/blockchain/hash)

Let's try hashing a bunch of transactions!

You can find the transaction hex in any transaction on mempool.space:
- Example: [https://mempool.space/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964](https://mempool.space/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964)
- API: [https://mempool.space/api/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964/hex](https://mempool.space/api/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964/hex)

![Merkle Tree Visualization](slides/slide-30.png)

---

## Block Headers

![Block Headers Introduction](slides/slide-31.png)

Now that you understand hashing, merkle trees, and nonces, all of the elements of the block header should make sense.

**Think of the block header as the simplified version of the block**, with all of the transaction data hashed together into that one merkle root.

### Block Header Fields

![Block Header Fields](slides/slide-32.png)

Here are all of the fields in a block header, including their size in bytes:

![Block Header Code](slides/slide-33.png)

**Field Structure:**
- **Size** - The size of the block in bytes
- **Version** - The version number to track software upgrades
- **Timestamp** - Approximate creation time of the block (seconds from unix epoch)
- **Previous Block Hash** - Links to the previous block
- **Merkle Root** - Hash of all transactions
- **Nonce** - The mining field
- **Difficulty** - Difficulty_1_target / Current_target

The large difficulty number means: "The current target is 1/1,180,923,195.25 as easy as the original target" (expressed in decimal).

---

![Transition](slides/slide-34.png)

## Linking Blocks into a Chain

### How Blocks Connect

![Linking Blocks](slides/slide-35.png)

As a node receives incoming blocks from the network:
1. It will validate these blocks
2. Then link them to the existing blockchain

### The Linking Process

To establish a link, a node will:
- Examine the incoming block header
- Look for the previous block hash
- Add this new block to the end of the chain, making the blockchain longer

![Blockchain Visualization](slides/slide-36.png)

**Interactive Demo:** [https://andersbrownworth.com/blockchain/blockchain](https://andersbrownworth.com/blockchain/blockchain)

![Blockchain Demo](slides/slide-37.png)

---

## Cryptographic Time Stamping

![Cryptographic Time Stamping](slides/slide-38.png)

Bitcoin is fundamentally a **cryptographic timestamp server** - a decentralized clock that uses blocks instead of seconds to measure time and establish the chronological order of transactions.

---

## Bitcoin Mining

![Bitcoin Mining Introduction](slides/slide-39.png)

But, how do blocks get made? What's the purpose?

### What is Mining?

Mining Bitcoin isn't like mining for gold - there's no digging involved. However:
- It **is** the way that coins enter circulation
- At the same time, it's how **transactions are processed**

By choosing to blend these two functions in one, Satoshi created a **lottery and financial incentive engine to secure the monetary network**.

### Mining in Simple Terms

In the simplest terms, mining is the process of **hashing the candidate block header repeatedly, changing one parameter, until the resulting hash matches a specific target**.

### The Six Main Functions of Mining

#### 1. Permanently Record Transactions
- Records transactions on the blockchain (or timechain)
- Pulls verified transactions from the mempool and puts them into blocks
- Hashing nonces, finding solutions to the proof of work, and broadcasting blocks

This makes Bitcoin a **decentralized timestamp server** (aka a clock). Mining permanently records the order of transactions and establishes a flow of time. Instead of seconds, it's blocks.

#### 2. Establishing Nakamoto Consensus

**Nakamoto Consensus:** This consensus mechanism ensures that all participants agree on the state of the blockchain. The longest chain, with the most cumulative proof of work, is considered the valid chain. This decentralized approach to consensus means that no central authority dictates the state of the ledger.

#### 3. Peaceful Conflict Resolution

**Resolving Conflicts:** When two blocks are mined simultaneously, miners build on the block they received first. The chain that accumulates the most proof of work (the longest chain) becomes the accepted chain. This method resolves conflicts in a decentralized manner without needing a central arbiter.

#### 4. Solving the Byzantine General's Problem

The longest chain, with the most work put into it, is the correct order of transactions. There's no room for disagreement. Conflicts in the order of time are solved through mining, not through force, ensuring peaceful conflict resolution.

#### 5. Securing the Network

**Hash Rate Force Field:**
- In order to change the flow of time, you need to sustain a majority of the hashing power
- The more hashing, the higher the forcefield protecting the legitimacy of the network
- Prevents double-spending attacks by ensuring the integrity and chronological order of transactions

**Benefits of Decentralized Mining:**
- **Decentralized Network Control** - No single entity can control the Bitcoin network
- **Trustless Verification** - Minimizes the need for trust in any central authority
- **Censorship Resistance** - Protects against censorship
- **Economic Security** - Prohibitively expensive for any single actor to attack
- **Geographic Distribution** - Reduces risk of regional disruptions

#### 6. New Currency Issuance

**Coinbase Transactions/Block Rewards:**
- This will end sometime in 2140

**Signaling for Soft Fork Software Updates:**
- Miners signal support for protocol changes through block version bits

### Network Self-Perpetuation & Preservation Mechanism

**Financial Incentives - Game Theory Feedback Loop:**
- Mining is a lottery that encourages participation in the network
- As the price rises, mining becomes more profitable, encouraging more people to enter the market
- The game theory of mining keeps miners honest - they have to exert real time and energy to mine new Bitcoin
- They have a financial incentive to maintain the current chain
- Miners are financially incentivized to act honestly because rewards are tied to the continued success of the network

**Attack Economics:**
- Any attacker would have to compete in this lottery with people trying to earn money
- Bitcoin is an "if you can't beat them, join them" game where it's exponentially easier to participate fairly
- Bitcoin is a win-win for all participants and encourages/incentivizes participating in the game
- Since mining is also a competition, it assists in the global decentralization of the network
- Winning money has the additional effect of securing the network and time chain, making Bitcoin the **largest and most secure supercomputer in the world**

---

![Transition](slides/slide-40.png)

## Difficulty Target

![Difficulty Target Introduction](slides/slide-41.png)

Before we jump into what 'mining' actually is, it's important we discuss what a **difficulty target** is.

### Simple Example: Dice Rolling

Let's say your task is to roll a pair of dice until you get a roll that added together is under 4:
- Out of 36 potential rolls, only 3 equal less than 4
- That's a 1/12 chance
- Now if I asked you to roll snake eyes, that's a 1 in 36 chance - much harder

### Bitcoin Mining is Similar

Bitcoin mining is very similar - the miners are basically rolling dice. If too many join the network, the target gets smaller and smaller, making it harder and harder to roll under the number.

### The Technical Details

![Difficulty Target Technical](slides/slide-42.png)

In Bitcoin mining, **miners are trying to find a nonce that, when combined with the block header, produces a SHA-256 hash that is numerically smaller than a target value**. (You can also think of it like a limbo bar.)

**Important Points:**
- The result is a 256-bit number. Always. No more, no less.
- This doesn't mean the actual number has literal "zeroes" in the front
- It just means the number is very small when expressed in hex

**How It Works:**
- The target for mining is a 256-bit number (technically in binary not in hexadecimal - hex is just more compact and easy to read)
- If the target is small, then only small hashes (with lots of leading zeros in binary) will satisfy it
- **More leading zeros = smaller number = harder to find**

### Try It Yourself

![Proof of Work Demo](slides/slide-43.png)

**Interactive Demo:** [https://andersbrownworth.com/blockchain/hash](https://andersbrownworth.com/blockchain/hash)

Let's try a bunch of different words and see if we can get two zeros!

Example: "Hello my name is gianc"

**This is what mining is - just guessing and checking.**

---

## Proof of Work

![Proof of Work Explained](slides/slide-44.png)

This whole process of **guessing the nonce, hashing, and trying again, is proof of work**.

Like a dice roll, you can prove probabilistically that you must have tried guessing at least a certain number of times. Bitcoin uses this as proof that you did the work to mine a block.

### How Proof of Work Functions

**The Competition:**
- Miners compete to solve a cryptographic challenge
- They try random nonces until they find one that, when hashed with the block's contents, produces a hash below a target difficulty
- This process is computationally expensive, which ensures scarcity of block production and makes attacks costly

**Security Through History:**
Because the append-only ledger is chained together by hashes of the previous block, reordering transactions in the past requires finding new nonces to find new proofs of work, thereby establishing a cost to changing the history of transactions.

### What is Proof of Work?

**Analogies:**
- Proof of work is like a CAPTCHA puzzle that makes you do a little task to confirm you aren't a bot
- It's like a test you would take in high school - a total waste of time and energy, but it proves you know the material
- It is the credibility that you put in the work to learn

**In Bitcoin:**
The hashing function of nonces is technically completely useless, except that it proves miners are spending time and energy protecting the network. It's cryptographic proof that the system is being secured, and that transactions are valid.

### Proof of Work Secures Bitcoin

**Key Benefits:**
- **Secures the ledger** without a central authority
- **Makes rewriting history** prohibitively expensive
- It's not "solving puzzles" - it's **brute-force guessing a valid nonce**
- The network agrees on the **longest chain with the most work**
- This enables **trustless decentralized consensus**, secured by energy not authority

**The "Truth" in Bitcoin:**
The "truth" in Bitcoin is the valid chain with the most accumulated proof-of-work.

### Why This Enhances Reliability

Because there's no central authority determining who has what money, whose transactions are valid, it becomes **impossible for any one special interest group to censor transactions**.

---

## A Critical Quote

![Der Gigi Quote](slides/slide-45.png)

> **"A failure to understand Proof of Work is a failure to understand Bitcoin."**
> — DER GIGI

One of my favorite quotes. It's really true, but it's not just about understanding the technicals behind proof of work, but **why Bitcoin uses it**.

If you've gotten this far and can understand all of the mining prerequisites, ultimately culminating in proof of work, you can say you **understand how Bitcoin works**.

---

## Prerequisites

* Laptop + admin rights; charger
* Curiosity and willingness to learn
* No prior Bitcoin knowledge required

---

## Agenda (suggested timing)

1. **Why Learn Bitcoin?** (5 min)
2. **Bitcoin's Technical Components Overview** (5 min)
3. **The Mempool** (5 min)
4. **Hexadecimal Format** (5 min)
5. **Hashing & SHA-256** (10 min)
6. **Nonces** (5 min)
7. **Merkle Trees** (10 min)
8. **Block Headers** (5 min)
9. **Linking Blocks into a Chain** (5 min)
10. **Cryptographic Time Stamping** (5 min)
11. **Bitcoin Mining Functions** (10 min)
12. **Difficulty Target** (10 min)
13. **Proof of Work** (10 min)
14. **Q&A** (5-10 min)

---

## Resources and Links

### Interactive Demonstrations:
- **SHA-256 Hash Tool:** [https://andersbrownworth.com/blockchain/hash](https://andersbrownworth.com/blockchain/hash)
- **Block Demonstration:** [https://andersbrownworth.com/blockchain/block](https://andersbrownworth.com/blockchain/block)
- **Blockchain Demonstration:** [https://andersbrownworth.com/blockchain/blockchain](https://andersbrownworth.com/blockchain/blockchain)

### Live Bitcoin Resources:
- **Mempool Explorer:** [https://mempool.space/](https://mempool.space/)
- **Live Transaction Feed:** [https://bitfeed.live/](https://bitfeed.live/)

### Example Transactions:
- [Transaction Example](https://mempool.space/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964)
- [Transaction Hex API](https://mempool.space/api/tx/38adbdef1dfeb168cd2c7ef688a0a81f406196a312e54e53eb63511a42b1f964/hex)

---

## Instructor Notes

* Have all interactive demos bookmarked and ready
* Test all links before class starts
* Consider having backup internet connection
* Prepare examples for hashing demonstrations
* Be ready to explain concepts multiple ways
* Encourage questions throughout

---

> 📅 **Looking for date/time/location?**
> See the current [Event Page](./index.md)
