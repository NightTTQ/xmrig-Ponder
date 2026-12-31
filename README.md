# XMRig

[![GitHub downloads](https://img.shields.io/github/downloads/NightTTQ/xmrig-Ponder/total.svg)](https://github.com/NightTTQ/xmrig-Ponder/releases)
[![GitHub release](https://img.shields.io/github/v/release/NightTTQ/xmrig-Ponder.svg)](https://github.com/NightTTQ/xmrig-Ponder/releases)
[![GitHub release date](https://img.shields.io/github/release-date/NightTTQ/xmrig-Ponder.svg)](https://github.com/NightTTQ/xmrig-Ponder/releases)
[![GitHub license](https://img.shields.io/github/license/NightTTQ/xmrig-Ponder.svg)](https://github.com/NightTTQ/xmrig-Ponder/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/NightTTQ/xmrig-Ponder.svg)](https://github.com/NightTTQ/xmrig-Ponder/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/NightTTQ/xmrig-Ponder.svg)](https://github.com/NightTTQ/xmrig-Ponder/forks)

XMRig Ponder is based on [XMRig](https://github.com/xmrig/xmrig), an open-source, cross-platform CPU/GPU miner and [RandomX benchmark](https://xmrig.com/benchmark). It supports RandomX, KawPow, CryptoNight and [GhostRider](https://github.com/xmrig/xmrig/tree/master/src/crypto/ghostrider#readme). Ponder binaries are available for Windows, Linux and macOS.

## Mining backends
- **CPU** (x86/x64/ARMv7/ARMv8/RISC-V)
- **OpenCL** for AMD GPUs.
- **CUDA** for NVIDIA GPUs via external [CUDA plugin](https://github.com/xmrig/xmrig-cuda).

## Download
* **[Binary releases](https://github.com/NightTTQ/xmrig-Ponder/releases)**
* **[Build from source](https://xmrig.com/docs/miner/build)**

## Usage
The preferred way to configure the miner is the [JSON config file](https://xmrig.com/docs/miner/config) as it is more flexible and human friendly. The [command line interface](https://xmrig.com/docs/miner/command-line-options) does not cover all features, such as mining profiles for different algorithms. Important options can be changed during runtime without miner restart by editing the config file or executing [API](https://xmrig.com/docs/miner/api) calls.

* **[Wizard](https://xmrig.com/wizard)** helps you create initial configuration for the miner.
* **[Workers](http://workers.xmrig.info)** helps manage your miners via HTTP API.

## Hash tests
Run the offline CPU hash suite without pool, API, or miner network dependencies:

```bash
./tests/hash/check.sh
```

The script builds the standalone hash-test binary and runs both the regular known-answer suite and the full RandomX mode checks.

## Donations
* Default donation 5% (5 minutes in 100 minutes) can be increased via option `donate-level` or disabled in source code.
* XMR: `48edfHu7V9Z84YzzMa6fUueoELZ9ZRXq9VetWzYGzKt52XU5xvqgzYnDK9URnRoJMk1j8nLwEVsaSWJ4fhdUyZijBGUicoD`

## Developers
* **[xmrig](https://github.com/xmrig)**
* **[sech1](https://github.com/SChernykh)**

## Contacts
* support@xmrig.com
* [reddit](https://www.reddit.com/user/XMRig/)
* [twitter](https://twitter.com/xmrig_dev)
