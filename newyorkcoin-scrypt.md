![NewYorkCoin scrypt and blocks explainer](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Scrypt and 30-Second Blocks: How the Network Works

Proof of work, Kimoto Gravity Well, merged mining and what it means for users.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


The current <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> runs the scrypt proof-of-work rules on the same March 2014 chain.

NewYorkCoin uses scrypt proof of work with a 30-second block target. Each block retunes difficulty through Kimoto Gravity Well, and miners can merge-mine NYC with another scrypt coin through AuxPoW with chain ID 1985. The design gives fast confirmations and lets the chain share hash power with larger scrypt networks.

<!-- ARTICLE-BODY-BEGIN -->

## Scrypt proof of work in plain terms

Miners collect recent transactions into a block, then hash the block header with the scrypt algorithm and compare the result with a target. A hash below the target is a valid block, and the miner broadcasts it to the network. Nodes check the hash and the transactions, then add the block to their copy of the chain.

Scrypt is memory-hard, which is why it runs on scrypt ASIC miners and graphics cards rather than the SHA-256 machines built for Bitcoin. Litecoin and Dogecoin use the same algorithm; our guide to <a href="https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-vs-litecoin.md">NewYorkCoin and Litecoin technical differences</a> sets the chain rules side by side.

## Why 30-second blocks matter

A block every 30 seconds gives a payment a quick first confirmation and keeps the chain growing steadily. It also means more blocks to store: the chain passed 13.2 million blocks in 2026, and a new wallet downloads all of them on its first sync.

On a block explorer you can watch the height move about twice a minute. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">use a NewYorkCoin block explorer</a> shows where to read the latest height, block time and transaction count.

## Kimoto Gravity Well retargeting

Kimoto Gravity Well, or KGW, recalculates the difficulty target at every block from the timestamps of recent blocks. When total hashrate rises and blocks arrive faster than 30 seconds, the target tightens; when hashrate leaves and blocks slow down, the target loosens.

That keeps the average block time near 30 seconds even when miners move in and out, which suits merged mining where hashrate arrives in bursts. Difficulty is a network rule: miners and wallets do not set it.

## Merged mining and chain security

AuxPoW merged mining lets a miner submit the same scrypt work for NewYorkCoin and another scrypt coin. The NewYorkCoin node accepts the auxiliary proof under chain ID 1985 through the `getauxblock` RPC.

Merged mining opens the chain to more hash power, and it also means the total hashrate can move with the parent coin's market. In October 2018 the network suffered a 51% attack, when one entity controlled enough hashrate to reorganize recent blocks. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers how merged mining and solo mining work from the operator side.

## Addresses and network ports

Payments use legacy addresses that start with `R` and bech32 addresses with the `nyc` prefix. Payment requests use the `newyorkcoin:` URI scheme. The network listens on peer-to-peer port 17020 on mainnet and 27020 on testnet; the RPC port is 17021 on mainnet and 27021 on testnet.

Nodes speak protocol version 70012. A wallet that cannot connect is usually checking the wrong port or has no working peers; the addnode guide in this hub lists the current peer addresses from the repository.

## What the algorithm means for users

For a holder or a merchant, the algorithm decides two things: how fast a payment confirms and how many confirmations a payment needs. A 30-second target means a confirmation usually arrives quickly, while a large payment still deserves several confirmations after the 2018 history.

For a miner, scrypt sets the hardware class. For a node operator, the chain size sets the disk space. Install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and let it sync before you judge the chain from your own copy.

## FAQ

### How does NewYorkCoin proof of work work?

Miners hash block headers with scrypt, compare the hash with the difficulty target and broadcast a valid block. Nodes check the proof and the transactions.

### Why does NewYorkCoin use 30-second blocks?

A shorter target gives faster confirmations and steady chain growth. Difficulty retunes every block with Kimoto Gravity Well so the average stays near 30 seconds.

### What is Kimoto Gravity Well?

KGW is a per-block difficulty retargeting rule. It reads recent block timestamps and adjusts the target up or down to hold the 30-second average.

### Is NewYorkCoin merged-mined?

Merged mining is supported through AuxPoW with chain ID 1985 and the `getauxblock` RPC. Pools can merge-mine NYC alongside another scrypt coin; solo mining works without it.

<!-- ARTICLE-BODY-END -->

## How to install NewYorkCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe">NewYorkCoin-core-wallet-v2.1.2-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `e0acd97ae2baeb5f9eca95f6b85b17709fc169c339503dd9e1ff52103ef4e6aa`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg">NewYorkCoin-core-wallet-v2.1.2-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `656f8525b925f762f585f25af4011f231e4fd3c3a10601850d0d7adb9ce973b9`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip && unzip -o app.zip && chmod +x newyorkcoin-qt && ./newyorkcoin-qt
```

Manual install:
1. Download <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip">NewYorkCoin-core-wallet-v2.1.2-linux.zip</a>.
2. Extract the archive.
3. Run `newyorkcoin-qt`.

Check the download: run the command below and compare the result with `5dd3691e4c29e8d5fb4d51aeeb7dacd4cb9831f75a405bc336f67d70a19280e1`.

```bash
sha256sum app.zip
```


## Related guides
[NewYorkCoin mining guide](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md)
[NewYorkCoin vs Litecoin technical differences](https://github.com/nyc-coin/newyorkcoin-safety-guide/blob/HEAD/newyorkcoin-vs-litecoin.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
