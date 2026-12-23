![NewYorkCoin full node setup guide](assets/newyorkcoin-mining-guide-article-banner.png)

# How to Run a NewYorkCoin Full Node and Connect to the Network

Install nycd, open the right ports, add peers and check the height.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Run the node binaries from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so your node speaks protocol 70012 and validates with the current rules.

A NewYorkCoin full node stores and validates the whole chain and serves blocks and transactions to wallets and peers. The release ships the daemon `nycd` and the command-line client `nyc-cli`; the desktop wallet `nyc-qt` is itself a full node with a window. This guide sets up the daemon, connects it to peers and checks that it keeps up with the chain.

<!-- ARTICLE-BODY-BEGIN -->

## What a full node does

A full node downloads every block, checks every signature and coin rule, and relays valid blocks and transactions to its peers. It listens on peer-to-peer port 17020 and accepts connections from other nodes and wallets.

Running your own node means your wallet does not depend on someone else's server for its balance. It is also the base for solo or merged mining, since pools call the node's `getauxblock` RPC.

## Install the node software

Download the release file for your system from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and check its SHA-256 value against the release page. On Windows run the installer, on macOS open the disk image and on Linux extract the zip archive.

The release includes `nycd` (daemon), `nyc-cli` (CLI client), `nyc-qt` (desktop wallet), `nyc-tx` (transaction utility) and `nyc-wallet` (wallet utility). Service files on Linux can use the alias names `newyorkcoind` and `newyorkcoin-cli`.

The chain holds more than 13.2 million blocks, so plan disk space for the full chain before the first sync.

## Write newyorkcoin.conf

Open the data folder and create `newyorkcoin.conf`. On Linux the default folder is `~/.newyorkcoin/`. On Windows and macOS it is the NewYorkCoin application folder; open Settings in the desktop wallet to see the exact path. With the daemon, pass `-datadir=<path>` to use a custom folder.

Add the peer lines and local RPC credentials:

```ini
addnode=24.52.248.184
addnode=37.59.20.42
addnode=66.70.182.1
addnode=85.19.25.38
rpcuser=nycnode
rpcpassword=choose-a-long-password
```

The four nodes come from the repository README, dated April 2026. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md">add peers in newyorkcoin.conf</a> explains how the peer list works and why addresses from forum posts do not belong in the file.

## Start nycd and check the sync

Start the daemon and watch its output. On Linux, `nycd -daemon` runs it in the background. Then query it with the CLI client:

```text
nyc-cli getconnectioncount
nyc-cli getblockcount
nyc-cli getpeerinfo
```

A healthy node reports one or more connections and a block count that climbs toward the network height. First sync from the 2014 genesis block takes time; the node writes its progress to `debug.log` in the data folder.

## Expose RPC for mining and tools

RPC listens on port 17021 on mainnet and 27021 on testnet. Keep `rpcbind` on localhost and never forward the RPC port on your router; the credentials give full control of the node and any wallet it loads.

For merged mining, a pool calls `getauxblock` on the node with chain ID 1985. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining setup</a> covers the RPC settings and the miner side. On testnet, use peer-to-peer port 27020 and RPC port 27021 for practice runs.

## Keep the node healthy

Check the block height against a public explorer every week. When the node lags behind the explorer, read the connection count and the log. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md">check blocks and transactions on a block explorer</a> shows where to read the network height and the latest block time.

Refresh the release when a new tag appears on the official repository. Back up `wallet.dat` if the node loads a wallet with coins, and keep the data folder on a drive with free space.

## FAQ

### How do I run a NewYorkCoin full node?

Install `nycd` and `nyc-cli` from the official release, add peer lines and RPC credentials to `newyorkcoin.conf`, start the daemon and let it sync to the network height.

### Does a full node need a wallet?

The daemon `nycd` runs without loading a wallet. The desktop wallet `nyc-qt` is a full node with a wallet included.

### Which ports does a NewYorkCoin node use?

Peer-to-peer port 17020 on mainnet and 27020 on testnet; RPC port 17021 on mainnet and 27021 on testnet. Keep RPC closed to the internet.

### How do I know my node is synced?

Compare `nyc-cli getblockcount` with the latest height on a block explorer, and confirm `getconnectioncount` is above zero.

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
[Add peers in newyorkcoin.conf](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-addnode-peers.md)
[Use a NewYorkCoin block explorer](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-block-explorer.md)
[NewYorkCoin mining guide](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
