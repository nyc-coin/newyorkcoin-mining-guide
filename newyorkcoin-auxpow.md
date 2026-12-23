![NewYorkCoin merged mining AuxPoW guide](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Merged Mining (AuxPoW): How It Works

Chain ID 1985, getauxblock and what a merged miner needs to know.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


The <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> ships the node and the `getauxblock` RPC that merged-mining pools build on.

NewYorkCoin supports AuxPoW merged mining with chain ID 1985, hex 0x07C1. A miner or pool can mine another scrypt coin and submit the same work for NewYorkCoin, so one hash attempt counts toward both chains. The pool calls `getauxblock` on a NewYorkCoin node, and the node validates the auxiliary proof when a block is found.

<!-- ARTICLE-BODY-BEGIN -->

## What merged mining solves

A small scrypt chain competes for hashrate with much larger scrypt coins. Merged mining lets a miner point hash power at a parent chain and include NewYorkCoin work at the same time, without choosing between them. The parent chain pays its reward and NewYorkCoin pays its block reward when the merged work solves a NewYorkCoin block.

Both chains use <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md">the scrypt proof-of-work algorithm</a>, which is what makes the shared work possible. The parent block carries a commitment to the NewYorkCoin block, so each chain validates its own rules.

## How AuxPoW works on NewYorkCoin

AuxPoW, or auxiliary proof of work, records the NewYorkCoin block inside the coinbase of the parent block. The header of the parent block commits to a merkle root of the auxiliary chain hashes. When the parent block is found, the miner also has a valid header for NewYorkCoin under its own target.

NewYorkCoin is identified by chain ID 1985 in the auxiliary chain merkle tree, so a parent block can carry work for several auxiliary chains at once. The NewYorkCoin node checks the proof against its own chain ID and difficulty rules before it accepts the block.

## The getauxblock RPC in practice

A pool operator runs a synced NewYorkCoin node with RPC enabled in `newyorkcoin.conf`: set `rpcuser` and `rpcpassword`, keep RPC on port 17021 and leave the port closed to the internet. The pool then calls `getauxblock`.

The call returns the current auxiliary block: its hash, the target and the chain ID 1985 data the pool needs. The pool builds the merged work into the parent block template. When a parent block is found, the pool submits the auxiliary proof back through `getauxblock` with the block hash and the proof.

Node operators can run the daemon `nycd` or the desktop wallet from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a>. The README documents the RPC and the chain ID, and the daemon logs show accepted auxiliary blocks.

## For miners and for pool operators

A miner does not call `getauxblock` directly. The miner connects to a pool that supports merged mining for NewYorkCoin, and the pool handles the auxiliary work behind the scenes. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md">check a NewYorkCoin mining pool before you join</a> lists the questions to ask, including whether the pool merge-mines NYC.

A pool operator needs a synced NewYorkCoin node, a parent-chain node for the merge-mined coin, and the pool software configured with both. Start on testnet port 27020 and RPC port 27021 before you move the setup to mainnet.

## What AuxPoW does not change

AuxPoW does not change the NewYorkCoin block target or the retargeting: the chain still aims for a 30-second block and adjusts difficulty every block with Kimoto Gravity Well. It does not change the reward schedule, the `R` address format or the scrypt algorithm.

Merged mining is an option, not a requirement. A miner can mine NewYorkCoin directly. Our <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers solo mining, pool mining and the full setup in one sequence.

## FAQ

### Does NewYorkCoin use merged mining?

Yes. NewYorkCoin supports AuxPoW merged mining with chain ID 1985 and the `getauxblock` RPC, so the same scrypt work can count for NYC and another scrypt coin.

### What is chain ID 1985 in NewYorkCoin?

It is the auxiliary chain identifier, hex 0x07C1, that marks NewYorkCoin work inside a merged-mining parent block.

### Do I need to mine Litecoin to get NYC?

No. You can mine NewYorkCoin directly or merge-mine NYC alongside another scrypt coin through a pool that supports AuxPoW.

### Is merged mining required to mine NewYorkCoin?

No. It is an option for miners and pools that want to share hash power with another scrypt chain. Solo and pool mining of NYC work without it.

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
[Check a NewYorkCoin mining pool](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md)
[NewYorkCoin scrypt and 30-second blocks](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
