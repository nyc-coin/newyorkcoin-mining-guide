![NewYorkCoin mining guides](assets/newyorkcoin-wallet-guide-hub-banner.png)

# NewYorkCoin Mining Guides: Scrypt, Pools, AuxPoW and Node Setup

How to start mining NewYorkCoin (NYC), check a pool, run a node and read the chain.

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


> Eight guides for scrypt mining, AuxPoW merged mining, pool checks, hardware choices, common mining errors and full-node setup.

## What these NewYorkCoin mining guides cover

NewYorkCoin uses scrypt proof of work with 30-second block targets and Kimoto Gravity Well retargeting. Miners can work solo against their own node, join a scrypt mining pool, or merge-mine NYC alongside another scrypt coin through AuxPoW with chain ID 1985 and the `getauxblock` RPC. These eight guides cover the whole path from hardware choice to a confirmed payout.

The set starts with the mining guide, which explains what you need and how the setup sequence runs. It then covers pool checks and payout rules, the merged-mining RPC in practice, the scrypt hardware classes and the power and noise to plan for. Two guides handle the practical problems: why a miner gets no work or rejected shares, and how to read blocks, transactions and confirmations on a block explorer. The last guide sets up the full node, `nycd` and `nyc-cli`, the base for solo mining, merged mining and independent chain checks. There are no profitability figures in these guides; each one gives the numbers to measure yourself and points back to the release page for the current node software and its SHA-256 values.

## Mining guides by task

### Start mining and choose hardware

- [NewYorkCoin Mining Guide: How to Start Mining NYC](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md) - scrypt hashing, solo or pool, the node RPC and the cost checklist.
- [NewYorkCoin Scrypt Mining Hardware: What You Need](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt-hardware.md) - ASIC or graphics card, power draw, noise and what to test first.
- [Why Can't I Mine NewYorkCoin? Common Setup Errors and Fixes](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md) - read the miner log and fix no work, rejected shares and stale work.

### Pools and merged mining

- [NewYorkCoin Mining Pools: How to Check a Pool Before You Join](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md) - payout schemes, fees, minimum payouts and why a payout looks low.
- [NewYorkCoin Merged Mining (AuxPoW): How It Works](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md) - chain ID 1985, the getauxblock RPC and what a pool sets up.

### Network, explorers and full nodes

- [NewYorkCoin Scrypt and 30-Second Blocks: How the Network Works](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md) - proof of work, Kimoto Gravity Well, merged mining and the ports.
- [NewYorkCoin Block Explorer: How to Check Blocks and Transactions](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md) - read the latest height, a transaction and an address page.
- [How to Run a NewYorkCoin Full Node and Connect to the Network](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md) - install nycd, write newyorkcoin.conf, add peers and check the height.

## Common mining problems and where to start

| Symptom | Start with |
| --- | --- |
| Miner runs but shows no work | [Fix mining errors](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md) |
| Shares are rejected or stale | [Fix mining errors](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md) |
| Pool dashboard shows no shares | [Check pool settings](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md) |
| Payout is lower than expected | [Why payouts look low](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md) |
| Solo mining finds no blocks | [Solo or pool mining](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md) |
| Node shows 0 connections | [Run a full node](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-full-node.md) |
| Confirmation count looks wrong | [Read the block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md) |
| Pool cannot submit merged work | [AuxPoW and getauxblock](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md) |

The first fix for any mining or node problem is the same: install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin release page</a>, check its SHA-256 value and let the node sync before you point a miner at it.

## Questions miners ask

### How do I mine NewYorkCoin?

Get scrypt mining hardware, then point it at a pool that lists NYC or at your own synced node. The mining guide lists the full sequence from the node to the first reward.

### What is AuxPoW merged mining on NewYorkCoin?

AuxPoW lets a miner submit the same scrypt work for NewYorkCoin and another scrypt coin. The node accepts the auxiliary proof under chain ID 1985 through the `getauxblock` RPC.

### What hardware do I need to mine NYC?

Scrypt hardware: an ASIC built for scrypt coins, a graphics card or older boards. Compare hashrate, power draw, efficiency and noise before you buy.

### Why are pool payouts low?

Check rejected and stale shares, the pool fee, the minimum payout threshold and the payout schedule. Short windows of pool luck and difficulty changes also move the amount.

### What does a NewYorkCoin block reward pay?

A valid block pays the miner the block reward plus the fees of the transactions in that block. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-max-supply.md">max supply and total supply</a> covers how new coins enter circulation with each block.

### How do I read a miner payout on chain?

Copy the payout transaction ID from the pool and open it on a block explorer. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">read blocks and transactions</a> explains the confirmations, outputs and fee on the transaction page.

### Do I need a full node to mine?

A pool miner does not run a node; the pool does. Solo mining and merged mining run against your own `nycd` node with RPC enabled on port 17021.

## About these guides and license

These guides are published by the `nyc-coin` account under the MIT License for NewYorkCoin (NYC). They describe the node and wallet software as it ships in release v2.1.2. The [main repository](https://github.com/nyc-coin/newyorkcoin-wallet) holds the source code and releases, the [wallet guide hub](https://github.com/nyc-coin/newyorkcoin-wallet-guide) covers the desktop wallet, and the [safety guide hub](https://github.com/nyc-coin/newyorkcoin-safety-guide) covers verification, fees and supply.
