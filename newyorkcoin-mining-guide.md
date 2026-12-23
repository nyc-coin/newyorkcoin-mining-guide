![NewYorkCoin mining guide](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Mining Guide: How to Start Mining NYC

Scrypt hashing, solo or pool, the node RPC and the checks before you spend.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Start with the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a>; it ships the node and the `getauxblock` RPC that merged-mining pools use.

NewYorkCoin mining uses scrypt proof of work with 30-second block targets. You can mine solo against your own full node, join a mining pool, or merge-mine NYC alongside another scrypt coin through AuxPoW. This guide gives no profitability figures: count the hardware, electricity and pool fees before you spend.

<!-- ARTICLE-BODY-BEGIN -->

## What NewYorkCoin mining needs

A miner needs scrypt hashing hardware, a way to submit work, and a NewYorkCoin address that starts with `R` to receive the rewards. NewYorkCoin uses the same scrypt algorithm as Litecoin and Dogecoin.

Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt-hardware.md">NewYorkCoin scrypt mining hardware</a> covers the hardware classes: ASIC miners built for scrypt coins, older units and graphics cards. Check the hashrate, the power draw and the noise level before you buy any machine.

## Solo mining or a pool

A pool combines the hashrate of many miners, pays per accepted share under its own rules, and smooths the reward timing. Solo mining keeps every block reward for you, but at a low hashrate the wait between rewards is long and uneven.

The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md">check a NewYorkCoin mining pool</a> lists the questions to ask before you join: coin list, payout scheme, fee, minimum payout and the pool's status page. Whichever route you pick, the address you give for payouts is one from your own wallet.

## Set up the node and check peers

Download the installer from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> and verify its SHA-256 value. Install it and start the wallet or the daemon `nycd`, then let the node sync to the network height before you point a miner at it.

Open `newyorkcoin.conf` in the data folder and add the peer lines published in the repository README so the node connects on port 17020. For RPC access, set `rpcuser` and `rpcpassword` in the same file; the RPC port is 17021 on mainnet. Keep the RPC port on localhost or behind a firewall, and never expose it to the internet.

On the desktop wallet, Help > Debug window > Information shows the version, the connections and the block height. Use `nyc-cli getblockcount` from a terminal for the same check on a headless node.

## Point the miner at the node or pool

For a pool, add a worker on the pool site and copy its stratum host and port into your miner configuration. The username is usually the account name plus the worker name, and the password is any value the pool asks for. Run the miner, watch the dashboard for accepted shares, and check again after an hour.

For merged mining, the pool calls `getauxblock` on a NewYorkCoin node with chain ID 1985 and submits the auxiliary proof when a parent-chain block is found. The guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md">NewYorkCoin merged mining and AuxPoW</a> explains that flow and what the pool operator sets up.

For solo mining, connect a miner or a solo stratum proxy to your synced node. If the miner shows no work, check the node height, the RPC credentials and the worker log.

## Watch the network and your first reward

Check that your node height climbs, that the miner submits shares and that the pool shows them as accepted. A reward shows on your wallet only after the pool sends a payout and the wallet validates that block; a solo block reward shows after the block matures.

If the miner runs but no shares are accepted, read <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-why-cant-i-mine.md">why you cannot mine NewYorkCoin</a> for the common setup errors. Most are a wrong stratum URL, a worker name mismatch, a stale pool or a node that has not finished its sync.

## Costs and honest expectations

Electricity is the largest running cost, followed by the hardware and pool fees. A scrypt ASIC draws hundreds of watts, so the power price decides whether any setup earns more than it costs. No guide can promise a profit, and the network difficulty adjusts every block with Kimoto Gravity Well as total hashrate changes.

Start small: run one machine or one graphics card, measure the power draw and the accepted hashrate over a week, and compare that with the pool payouts you actually received.

## FAQ

### How do I mine NewYorkCoin?

Get scrypt hardware, sync a NewYorkCoin node or join a scrypt pool that lists NYC, point the miner at the node or pool, and give an `R` address from your own wallet for rewards.

### What hardware do I need to mine NewYorkCoin?

Scrypt mining hardware: ASIC machines designed for scrypt coins, older units or graphics cards. Compare hashrate, power draw and price before you buy.

### Can I mine NYC with a CPU or GPU?

Yes, a graphics card can mine scrypt coins. Compare its hashrate with the network hashrate and the power cost before you rely on it.

### Do I need a NewYorkCoin node to mine?

A pool miner does not run a node; the pool does. Solo mining and merged mining run against your own node and its RPC.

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
[Check a NewYorkCoin mining pool](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md)
[NewYorkCoin merged mining and AuxPoW](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-auxpow.md)
[NewYorkCoin scrypt mining hardware](https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt-hardware.md)
[Download the latest NewYorkCoin release](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest)
