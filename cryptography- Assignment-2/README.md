# Cryptography and Blockchain Fundamentals

A menu-driven Python console application demonstrating SHA-256 hashing, RSA digital signatures, and an in-memory vehicle registration system.

## Features
- SHA-256 hashing of UTF-8 messages.
- RSA 2048-bit public/private key generation, RSA-PSS signing and public-key verification with SHA-256.
- Register and retrieve vehicles by number plate.
- Reject duplicate plates (ignoring case, spaces and hyphens), empty fields and invalid menu choices.

## Installation and usage
Requires Python 3.9+ and pip.

```bash
python -m pip install -r requirements.txt
python main.py
```

Menu: 1. Hash; 2. Sign; 3. Verify; 4. Register vehicle; 5. Retrieve vehicle; 6. Exit.

To verify a signature, copy the Base64 output from option 2, choose option 3 and enter the original message and signature. Changing the message causes verification to fail.

Example vehicle: GJ01AB1234, Raj, Swift. Retrieve using the same plate.

## Tests
```bash
python -m unittest -v
```

## Limitations
Vehicles and RSA keys exist only for the current session. Restarting clears records and generates a new key pair. This educational project demonstrates cryptographic fundamentals; it does not implement a distributed blockchain or production vehicle database.
