# Crypto Wallet Simulator

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![CustomTkinter](https://img.shields.io/badge/GUI-CustomTkinter-1f6feb)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A desktop crypto wallet simulator with a modern dark UI, built to show how a real wallet works under the hood:
seed phrases, encryption, transaction signing, fees, a mempool and an audit trail. **No real cryptocurrency is
involved**: balances and transfers are simulated, so it is safe for learning.

## Features

- **Wallet onboarding:** splash screen, terms of service, seed-phrase generation and login.
- **Seven assets:** BTC, ETH, SOL, USDT, USDC, POL and BNB, each with its own network and network fee.
- **Send, receive and history:** send with fee preview, receive with a QR code of your address, and a full
  transaction history.
- **Profile:** rename the wallet and set a profile picture.
- **Security layer:**
  - seed phrase encrypted with Fernet (AES-128-CBC with HMAC-SHA256);
  - transactions signed with HMAC-SHA256 and hashed with SHA-256;
  - input sanitisation and amount validation;
  - security and audit logs of every action.
- **Data structures in action:** a linked-list audit log, an undo stack, a transaction queue and a priority
  mempool (higher fee goes first).
- **Excel export:** wallet records saved to `admin/wallets.xlsx` with atomic writes.

## Getting started

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Inshal-Rabbani/crypto-wallet-simulator.git
cd crypto-wallet-simulator
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python wallet.py
```

Run it from the project folder: it loads images from `assets/` and the terms from `data/`.

## Project structure

```
crypto-wallet-simulator/
├── wallet.py            # the whole app: UI, wallet backend, security manager, data structures
├── assets/              # coin icons, logos, button icons, app icon
├── data/
│   └── TERMS_OF_SERVICE.txt
├── requirements.txt
└── LICENSE
```

The app creates `admin/` at runtime for the audit log, the security log and the wallet records. It is
gitignored, so your local test data stays out of the repository.

## Tech stack

Python · CustomTkinter · Pillow · cryptography (Fernet) · hashlib / hmac · qrcode · openpyxl

## Disclaimer

This is an educational simulator. It does not connect to any blockchain, and its keys and addresses must never
be used to hold real funds.

## Author

**Inshal Raza Rabbani** · [GitHub](https://github.com/Inshal-Rabbani)

## License

[MIT](LICENSE)
