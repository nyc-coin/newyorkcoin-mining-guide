![NewYorkCoin block explorer guide](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Block Explorer: How to Check Blocks and Transactions

Read a block, a transaction and an address, and compare the height with your wallet.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Keep your wallet in step with the chain using the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a>; the explorer shows the public state of the same chain.

A block explorer is a public web view of the NewYorkCoin chain. It shows the latest block height, individual blocks, transactions and address balances. Use it to confirm that a payment was mined, to read the fee a transaction paid, and to compare the chain height with your wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What a block explorer shows

A block explorer reads the public blockchain and turns it into searchable pages. You can search by block height, block hash, transaction ID or address. Every page leads back to blocks that any node stores.

Search for a public NewYorkCoin block explorer and open it. Confirm that it shows a recent block time before you rely on it; when you are unsure, compare two explorers.

## Read the latest block and block height

The home page shows the latest block: its height, its hash, its time and the number of transactions inside. The block height is the count of blocks since the March 2014 genesis block. In December 2026 the chain is above 13.2 million blocks.

Tap the latest height after a minute and reload. NewYorkCoin targets a 30-second block, so the height moves about twice a minute while miners find blocks. If the height does not move over several minutes, check a second explorer before you conclude the network is stuck.

## Check a transaction step by step

1. Copy the transaction ID from the wallet's Transactions tab or from the sender.
2. Paste it into the explorer search box and open the transaction page.
3. Read the status: in mempool, confirmed in a block, or not found.
4. Read the block height and the confirmation count.
5. Compare the output address and the amount with your record.
6. Subtract the sum of outputs from the sum of inputs to see the fee paid.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md">NewYorkCoin confirmation time</a> explains how block time and confirmations set the wait. A transaction that is not found on the explorer was never relayed; read the send guide before you resend.

## Check an address and a balance

Paste a legacy NewYorkCoin address, which starts with `R`, or a bech32 address with the `nyc1` prefix. The explorer lists every transaction that touched the address and the current unspent balance.

An address page is public. Anyone who knows your address can see its history and balance, so share a fresh address for each payment and do not publish a long-term savings address with your name.

## Why your wallet height differs from the explorer

A wallet shows a height behind the explorer when it is still syncing or when it has lost its peers. The wallet is right about its own local state, and the explorer shows the network tip. Run the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so the local copy validates the chain with the current rules, then compare the two numbers before you worry about a missing payment.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md">NewYorkCoin wallet sync fixes</a> covers the cases: 0 connections, a stalled progress figure and an old client.

The explorer's block time also shows how blocks arrive: <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md">NewYorkCoin scrypt and 30-second blocks</a> explains the proof of work behind the timing.

## FAQ

### Does NewYorkCoin have a block explorer?

Yes. Public block explorers show blocks, transactions and addresses on the NewYorkCoin chain. Search for one and confirm that it shows a recent block time.

### What is the current NewYorkCoin block height?

Open a block explorer and read the latest block. In December 2026 the chain is above 13.2 million blocks, with new blocks about every 30 seconds.

### How do I check my transaction on a NewYorkCoin block explorer?

Copy the transaction ID from your wallet, paste it into the explorer search box and read the status, block height, confirmations, outputs and fee.

### Why does my wallet show fewer confirmations than the explorer?

The wallet is behind the network tip. Check the connection count and the sync percentage, then follow the sync checks if the height does not move.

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
[NewYorkCoin confirmation time explained](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-confirmation-time.md)
[Fix NewYorkCoin wallet sync](https://github.com/nyc-coin/newyorkcoin-wallet-guide/blob/HEAD/newyorkcoin-wallet-not-syncing.md)
[NewYorkCoin scrypt and 30-second blocks](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
