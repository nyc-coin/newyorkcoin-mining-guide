![NewYorkCoin mining error fix guide](assets/newyorkcoin-mining-guide-article-banner.png)

# Why Can't I Mine NewYorkCoin? Common Setup Errors and Fixes

From no work to rejected shares: the checks that get a miner running.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Start with the node and RPC from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a>; an out-of-date node hands your miner the wrong work or none.

A miner that runs but earns nothing usually fails at one of four points: the node is not synced, the connection details are wrong, the pool does not list NYC, or the hardware is unstable. Read the miner log first, then work through the checks in order.

<!-- ARTICLE-BODY-BEGIN -->

## Read the miner log first

The miner prints a reason for every failure: connection refused, authorization failed, no work, invalid share, rejected share, GPU error. Open the log, read the last twenty lines and match the message to the sections below.

Write down the exact message before you change settings. The setup sequence in <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">the NewYorkCoin mining guide</a> lists every step in order, so you can compare your setup with the full picture.

## Check the node and the connection

For solo mining or a local node, confirm that the node is running and synced. Open Help > Debug window > Information in the wallet, or run `nyc-cli getblockcount` for the daemon, and compare the height with a public block explorer. A node that is still syncing cannot build valid work.

Confirm that `rpcuser` and `rpcpassword` in `newyorkcoin.conf` match the miner configuration, and that the miner points at RPC port 17021 on the same machine. A firewall that blocks localhost or a wrong port gives "connection refused".

Install the current build from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> if the node reports an older version. Old nodes use different protocol and peer settings.

## Check the worker and the pool settings

A pool miner needs three values to be exactly right: the stratum host, the stratum port and the worker name. The worker name is usually the account name followed by the worker name you created, separated by a dot. The password is the value the pool asks for, often `x`.

If the miner hashes but the pool dashboard shows no shares, the work is going to the wrong place. If the pool rejects every share, the coin, the algorithm or the worker name is wrong. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md">check a NewYorkCoin mining pool</a> covers the pool-side settings and the status page.

Check that the pool still lists NYC. A pool that drops the coin keeps accepting connections for a while and rejects the work.

## Check the hardware and the power

An unstable overclock produces rejected or stale shares. Reset the card or machine to stock settings, watch the temperature and check that the power supply can carry the load. On a graphics card, update the driver and confirm the miner supports that card's algorithm.

On an ASIC, check the pool URL format in the machine's own settings page. Some units want the wallet or worker in a separate field. A machine that reboots under load has a power or cooling problem, not a mining problem.

## When solo mining finds no blocks

A solo miner earns only when it finds a whole block, so at a low hashrate the expected wait can be long. Check the node height and the work the miner receives, then decide whether a pool suits you better.

Merged mining changes the picture: a pool can submit auxiliary work for NewYorkCoin through `getauxblock` with chain ID 1985, so the same hashing counts for another scrypt coin as well. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md">NewYorkCoin merged mining and AuxPoW</a> covers the flow.

## FAQ

### Why can't I mine NYC?

Read the miner log. Most failures come from a node that is not synced, wrong RPC credentials, a wrong stratum URL or worker name, a pool that does not list NYC, or unstable hardware.

### My miner hashes, but the pool shows no shares. Why?

The work is going to the wrong worker or place. Check the stratum host, port and worker name, and confirm that the pool lists NewYorkCoin.

### Why are my shares rejected or stale?

A wrong worker name, high latency to the pool, or an unstable overclock causes rejects and stale shares. Reset to stock settings and test again.

### Why do I never find a solo block?

A solo miner needs to find the whole block. At a small hashrate that takes a long time. A pool pays per accepted share and smooths the reward.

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
[NewYorkCoin merged mining and AuxPoW](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
