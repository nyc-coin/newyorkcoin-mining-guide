![NewYorkCoin mining pool guide](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Mining Pools: How to Check a Pool Before You Join

Payout rules, worker setup and the checks that catch a low payout.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Install the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> to hold your payouts and validate the chain behind them.

A mining pool takes work from many miners, submits blocks for them and pays out by its own rules. For NewYorkCoin you want a scrypt pool that lists NYC, shows a working status page and states its payout scheme, fee and minimum payout. Long-running scrypt pools have listed NYC among their coins; check any pool's current coin list and status page yourself.

<!-- ARTICLE-BODY-BEGIN -->

## What a mining pool does

The pool hands your miner a block template with a target, counts the valid shares you submit, and sends a NewYorkCoin block when the pool's combined hashrate finds one. Payout then follows the pool's scheme: pay per share, pay per last N shares or a proportional scheme with or without a minimum.

Some pools merge-mine NYC alongside another scrypt coin. Those pools call `getauxblock` on a NewYorkCoin node and submit the auxiliary proof for each block. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md">how AuxPoW merged mining works</a> explains the chain ID 1985 flow.

## Checks before you sign up

1. The pool lists NewYorkCoin (NYC) and supports scrypt miners.
2. The payout scheme, pool fee and minimum payout are written on the site.
3. The payout schedule and the network fee for sending a payout are stated.
4. The pool's status page loads and shows a live hashrate and recent blocks.
5. The pool explains how it handles orphans, stale shares and rejected shares.
6. The pool needs only a payout address from you, never a wallet file or a recovery phrase.

A pool that cannot state its fee or its minimum payout is not a pool to send hashrate to. Write down the answers before you start.

## Set up the worker and confirm shares

Create a worker on the pool, for example under your account name, and copy the stratum host and port into your miner. Point the miner at the pool and start it.

Within a few minutes the pool dashboard should show accepted shares. If the miner reports shares but the dashboard shows none, the worker name or the stratum URL is wrong. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md">fix common NewYorkCoin mining errors</a> lists the other causes.

Run the receiving wallet from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> on a machine you control. Copy the payout address from the Receive tab; NewYorkCoin legacy addresses start with `R`.

## Why payouts look low

A low payout usually has a simple arithmetic cause. Compare the hashrate the pool reports for your worker with the hashrate the miner shows, then check the rejected and stale share counts.

Other causes: the pool fee and the minimum payout threshold, pool luck over a short window, a network difficulty rise, or a payout schedule that pays once a day or once a week. A payout below the minimum sits on the pool balance until the threshold is reached.

Keep your own log: date, hashrate, accepted shares, pool balance and payout transaction ID. After a week you can compare your numbers with the pool's explanation.

## Pool records and your own numbers

Check each payout transaction ID on a NewYorkCoin block explorer and confirm the amount and the address. Compare the pool's reported balance with your own log before you open a ticket.

The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers the full setup from hardware to the first reward, including how to check that your payout address belongs to your own wallet.

## FAQ

### Why are my NYC mining pool payouts low?

Check the reported hashrate, stale and rejected shares, the pool fee, the minimum payout and the payout schedule. Short-term pool luck and difficulty changes also move the amount.

### How do I choose a NewYorkCoin mining pool?

Pick a scrypt pool that lists NYC, states its payout scheme, fee and minimum payout, shows a live status page and asks only for a payout address.

### Does a pool need my wallet file or recovery phrase?

No. A pool needs only your NewYorkCoin payout address, which starts with `R`. Any request for a wallet file, password or phrase is a scam.

### Do NewYorkCoin pools use merged mining?

Pools can use AuxPoW merged mining through the `getauxblock` RPC with chain ID 1985. Check the pool's own documentation for whether it merge-mines NYC.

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
[NewYorkCoin merged mining and AuxPoW](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md)
[Fix common NewYorkCoin mining errors](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
