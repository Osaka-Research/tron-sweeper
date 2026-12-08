# Tron Sweeper

**On-device Android foreground service that monitors a TRON wallet across multiple RPC nodes in parallel and automatically forwards incoming TRX to a destination address—with zero external servers and Keystore-encrypted keys.**

[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(minSdk%2026)-3DDC84?logo=android&logoColor=white)](app/build.gradle.kts)
[![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?logo=kotlin&logoColor=white)](app/build.gradle.kts)
[![Crypto](https://img.shields.io/badge/Crypto-secp256k1%20%2B%20BIP39%2FBIP32-orange)](app/src/main/java/com/harvest/tronsweep/TronKeypair.kt)
[![GitHub Stars](https://img.shields.io/github/stars/Osaka-Research/tron-sweeper?style=flat)](https://github.com/Osaka-Research/tron-sweeper)

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [Features](#features) · [Configuration](#configuration) · [Security Notes](#security-notes)

```mermaid
flowchart LR
    A[SweeperService<br/>800 ms poll loop] -->|POST /wallet/getaccount<br/>parallel 4s timeout| B1[TronGrid / Node 1]
    A -->|POST /wallet/getaccount<br/>parallel 4s timeout| B2[Node N]
    B1 & B2 -->|balance > feeReserveSun| C[Build Transfer<br/>POST /wallet/createtransaction]
    C -->|32-byte txID| D[On-Device Signer<br/>RFC 6979 secp256k1 + low-S]
    D -->|65-byte r‖s‖v| E[Parallel Broadcast<br/>POST /wallet/broadcasttransaction]
    E --> B1 & B2
```

---

## Why This Exists

Manually moving incoming TRX out of a watched or hot source wallet is slow, and running a sweeper script on a cloud VPS means uploading your private key to a remote machine. **Tron Sweeper** keeps key derivation, signing, and RPC racing directly on an Android device.

| Capability | Tron Sweeper (Android) | Manual Wallet Transfer | Cloud / VPS Sweeper Bot |
| :--- | :--- | :--- | :--- |
| **Private key custody** | On-device only (`EncryptedSharedPreferences` + Keystore) | On-device | Stored on remote server |
| **Reaction speed** | Configurable polling (`800 ms` default) | Human reaction time | Script interval + VPS latency |
| **RPC resilience** | Concurrent multi-URL balance checks & parallel broadcast | Single RPC endpoint | Custom retry/fan-out code needed |
| **Network routing** | Built-in `HTTP` (Basic auth) & `SOCKS` proxy support | Wallet app dependent | External proxy setup required |
| **Setup footprint** | Single Android app (`minSdk 26`, `targetSdk 34`) | Manual monitoring | Server + runtime + process supervisor |

---

## Features

- **Parallel Multi-Node Racing**: Races `/wallet/getaccount` across every configured API URL simultaneously (4,000 ms timeout each) and broadcasts signed transactions to all endpoints in parallel (8,000 ms timeout) so the fastest healthy node wins.
- **Deterministic On-Device Signing**: Signs TRON `txID` hashes locally using BouncyCastle secp256k1 ECDSA with RFC 6979 `HMacDSAKCalculator(SHA256Digest)`, low-S normalization, and EC recovery ID resolution (`r || s || v`).
- **Hex Key & BIP39 Seed Phrase Support**: Accepts a 64-character hex private key (with or without `0x`) or a 12/15/18/21/24-word mnemonic phrase derived along TRON's standard BIP44 path `m/44'/195'/0'/0/0`, previewing the derived `T...` address in the UI before saving.
- **Android Keystore Encrypted Storage**: Persists secrets, destination address, API keys, and proxy credentials in `EncryptedSharedPreferences` (`AES256_GCM` MasterKey, `AES256_SIV` keys, `AES256_GCM` values) with `android:allowBackup="false"`.
- **Foreground Service with Cooldown Guard**: Runs as a `START_STICKY` `dataSync` foreground service guarded by a coroutine `Mutex` and a 3,000 ms post-sweep cooldown to prevent double-spend attempts across racing nodes.
- **HTTP & SOCKS Proxy + Testnet Presets**: Routes all `HttpURLConnection` traffic through an optional `HTTP` or `SOCKS` proxy, supports `TRON-PRO-API-KEY` headers, and includes one-tap Shasta and Nile testnet switches with browser faucet shortcuts.

---

## Quick Start

> **Requirements:** Android SDK (compileSdk `34`, `minSdk 26`), JDK `17`, and Gradle `8.x` (or Android Studio).

1. **Clone the repository**
   ```bash
   git clone https://github.com/Osaka-Research/tron-sweeper.git
   cd tron-sweeper
   ```

2. **Run the unit tests and build the debug APK**
   ```bash
   gradle testDebugUnitTest assembleDebug
   ```
   *(Or open the project directory directly in Android Studio and click **Run**.)*

3. **Install, configure, and start watching**
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
   Open **Tron Sweeper** on your device (grant the notification permission on Android 13+), enter your API URL(s), source private key or mnemonic, and destination `T...` address, tap **Save config**, then tap **Start**.

---

## How It Works

1. **Poll Loop (`SweeperService.kt`)**: Every `pollIntervalMs` (default `800 ms`), the service launches concurrent coroutines against every configured API base URL (`POST /wallet/getaccount` with `{"address": "<base58>", "visible": true}`).
2. **Threshold & Lock Check**: When any endpoint returns `balance > feeReserveSun` (default `2,000,000` sun = `2 TRX`), the service acquires `sweepLock` (`Mutex`) and verifies the 3,000 ms cooldown has elapsed.
3. **Transaction Creation**: Requests an unsigned transfer for `balanceSun - feeReserveSun` via `POST /wallet/createtransaction`.
4. **Local Signing (`TronKeypair.kt`)**: Converts the returned 32-byte `txID` hex into a deterministic secp256k1 signature (`130` hex chars = 65 bytes) and attaches it to the transaction's `"signature"` JSON array.
5. **Parallel Broadcast & Feedback**: Submits `POST /wallet/broadcasttransaction` to all configured nodes concurrently, logs accepted `txid` values to the 200-line in-memory `SweepLog`, and updates the persistent foreground notification with a **Stop** action.

### Project Layout

```text
app/src/
├── main/
│   ├── AndroidManifest.xml                   # Permissions, allowBackup=false, dataSync service
│   ├── res/layout/activity_main.xml          # Dark-theme config, testnet presets, and live log UI
│   └── java/com/harvest/tronsweep/
│       ├── MainActivity.kt                   # Input validation, derived address preview, service controls
│       ├── SweeperService.kt                 # Foreground poll loop, Mutex sweep lock, parallel broadcast
│       ├── TronApiClient.kt                  # HttpURLConnection REST client for TronGrid/full-node APIs
│       ├── TronKeypair.kt                    # Private key / mnemonic parsing & RFC 6979 signing + recovery id
│       ├── TronCrypto.kt                     # secp256k1 point math, Keccak-256, 0x41 Tron address encoding
│       ├── Bip39Bip32.kt                     # PBKDF2-HMAC-SHA512 seed + BIP32 m/44'/195'/0'/0/0 derivation
│       ├── Base58.kt                         # Base58 + double-SHA256 Base58Check encoding/decoding
│       ├── WalletConfigStore.kt              # Keystore-backed EncryptedSharedPreferences storage
│       ├── ProxyConfig.kt                    # NONE / HTTP (Basic auth) / SOCKS proxy configuration
│       └── SweepLog.kt                       # 200-line timestamped ring-buffer logger for the UI
└── test/java/com/harvest/tronsweep/
    └── CryptoValidationTest.kt               # Address derivation, sign/recovery, and Base58Check tests
```

---

## Configuration

All settings are configured in the app UI and stored in `WalletConfigStore` (`tron_sweeper_secure_config`):

| Setting | Default | Description |
| :--- | :--- | :--- |
| **API base URLs** | `https://api.trongrid.io` | Newline-separated list of TRON full-node / TronGrid URLs raced in parallel. |
| **API key** | *(empty)* | Optional key sent in the `TRON-PRO-API-KEY` header to raise TronGrid rate limits. |
| **Source wallet** | *(required)* | 64-char hex private key (optional `0x`) or 12/15/18/21/24-word BIP39 mnemonic. |
| **Destination address** | *(required)* | Base58Check TRON `T...` address receiving swept funds. |
| **Poll interval (ms)** | `800` | Delay in milliseconds between parallel balance polling cycles. |
| **Fee reserve (sun)** | `2000000` | Minimum balance kept on the source wallet (`1 TRX = 1,000,000 sun`). Sweep triggers only when `balance > feeReserveSun`. |
| **Proxy type** | `NONE` | Optional `NONE`, `HTTP`, or `SOCKS` proxy applied to all API requests. |
| **Proxy host / port** | *(empty)* / `0` | Hostname/IP and port when using `HTTP` or `SOCKS`. |
| **Proxy credentials** | *(empty)* | Optional username/password (`Proxy-Authorization: Basic` for `HTTP` proxies). |

### Built-in Network Endpoints & Testnets

- **Mainnet**: `https://api.trongrid.io`
- **Shasta Testnet**: `https://api.shasta.trongrid.io` (Faucet: `https://shasta.tronex.io/`)
- **Nile Testnet**: `https://nile.trongrid.io` (Faucet: `https://nileex.io/join/getJoinPage`)
- **REST Endpoints Called**: `/wallet/getaccount`, `/wallet/createtransaction`, `/wallet/broadcasttransaction`

---

## Security Notes

- **Native TRX only**: Uses `/wallet/createtransaction` for native TRX transfers; it does not sweep TRC-20 tokens (e.g., USDT).
- **BIP39 checksum**: `Bip39Bip32.looksLikeMnemonic` checks word count (`12`, `15`, `18`, `21`, `24`) without an embedded 2048-word BIP39 dictionary. Always verify that the derived `source address: T...` preview in the UI matches your intended wallet before saving.
- **Authorized use**: Intended strictly for wallets you own and control. Never paste production keys onto untrusted devices or unverified builds.

---

If this project is useful to you, consider starring the repository so other developers can find it.
