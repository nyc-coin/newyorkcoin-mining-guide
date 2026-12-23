![NewYorkCoin scrypt mining hardware guide](assets/newyorkcoin-mining-guide-article-banner.png)

# NewYorkCoin Scrypt Mining Hardware: What You Need

ASIC or GPU, power, noise and the numbers to compare before you buy.

## Downloads - v2.1.2

<p align="center"><a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`NewYorkCoin-core-wallet-v2.1.2-win-setup.exe`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`NewYorkCoin-core-wallet-v2.1.2-macos.dmg`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`NewYorkCoin-core-wallet-v2.1.2-linux.zip`](https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest/download/NewYorkCoin-core-wallet-v2.1.2-linux.zip) |


Pair the hardware with the node software from the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">current NewYorkCoin release</a> so your payout wallet and node run the current code.

NewYorkCoin uses scrypt proof of work, the same algorithm family as Litecoin and Dogecoin. Miners built for scrypt coins apply to NYC: ASIC machines lead on hashrate, graphics cards work at a much smaller scale, and CPU mining is negligible. Compare hashrate, power draw, noise and price before you buy, and decide on the pool before the hardware arrives.

<!-- ARTICLE-BODY-BEGIN -->

## The hardware classes for scrypt

Scrypt is memory-hard: it uses memory on purpose to slow down custom hardware. The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-scrypt.md">NewYorkCoin scrypt and 30-second block explainer</a> covers the algorithm. This guide covers the machines that hash it.

Three classes exist today: ASIC miners built for scrypt coins, graphics cards, and older hardware such as FPGA boards. Each has a place depending on the power price and the budget.

## ASIC miners built for scrypt

An ASIC is a machine designed to do one job: compute scrypt hashes. Scrypt ASICs sold for Litecoin and Dogecoin also mine NewYorkCoin, because the hash function and the stratum work format are the same. NewYorkCoin targets 30-second blocks, so an ASIC can submit work for NYC continuously.

Compare spec sheets on four numbers: hashrate in megahashes per second, power draw in watts, efficiency in joules per megahash and the price. Check the power supply voltage for your country and the noise rating, which is often above 70 decibels.

## Graphics cards and older machines

A graphics card can mine scrypt coins through miner software, and it produces a small hashrate compared with an ASIC. That suits someone who wants to test the setup or use hardware they already own.

Before you rely on a card, check its hashrate on a scrypt coin, its power draw and the cooling in the room. A card that runs hot drops its speed. A worn card can fail after weeks of full load, so test it before you build around it.

## Power, heat and noise

Electricity is the largest running cost. Multiply the power draw in watts by the hours you run by your price per kilowatt-hour. A scrypt ASIC draws hundreds of watts, so a high power price turns a mining rig into a heater that costs money.

Plan the room before the machine arrives: airflow, a cool intake, a circuit that can carry the load and a way to limit the noise. Do not run mining hardware on the computer that holds your desktop wallet.

## Set up and test before you buy more

Point your first machine at a pool that lists NewYorkCoin. Our guide to <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-pools.md">check a NewYorkCoin mining pool</a> covers payout rules, fees and minimum payouts.

Keep the payout wallet and any local node on the <a href="https://github.com/nyc-coin/newyorkcoin-wallet/releases/latest">NewYorkCoin v2.1.2 release</a> so the address and the block data match the current chain.

The <a href="https://github.com/nyc-coin/newyorkcoin-mining-guide/blob/HEAD/newyorkcoin-mining-guide.md">NewYorkCoin mining guide</a> covers the full setup from the node to the first reward.

Run one machine for a week and log the accepted shares, the power use and the payouts you actually received. Use those numbers to decide whether to add a second machine.

## FAQ

### What hardware do I need to mine NewYorkCoin?

Scrypt mining hardware: an ASIC built for scrypt coins, a graphics card, or older boards. Compare hashrate, power draw, noise and price before you buy.

### Can I mine NYC on a laptop?

A laptop can run miner software, but its hashrate is small and it overheats under full load. Test with it only to learn the setup.

### How much electricity does a scrypt miner use?

ASIC units draw hundreds of watts; graphics cards draw a few hundred watts each. Multiply the watts by your hours and electricity price for the real cost.

### Do I need specific firmware to mine NewYorkCoin?

Use the firmware that the manufacturer or the pool supports, with a scrypt-capable miner. Confirm that the pool accepts the stratum protocol your miner speaks.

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
