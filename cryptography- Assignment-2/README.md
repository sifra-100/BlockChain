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

## Output Screenshots

The following screenshots demonstrate the successful execution of all menu options and validation features of the Cryptography and Blockchain Fundamentals application.

### 1. Main Menu and RSA Key Generation

The application successfully generates an RSA public-private key pair for the current session and displays six menu options for cryptographic operations and vehicle registration.

![Main Menu](Screenshots/Screenshot%202026-12-18%20124911.webp)

---

### 2. SHA-256 Hash Generation

The system accepts the input message "Hello..." and generates its SHA-256 hash using Python's hashlib library.

**Input Message:** Hello...

**Generated SHA-256 Hash:**

`d53d202d5a6b09896bc9075c6e8531a176aac88800c1fba8bf45af1654e22270`

![SHA-256 Hash Generation](Screenshots/Screenshot%202026-12-18%20124943.webp)

---

### 3. Digital Signature Generation

The application generates a digital signature for the message "Blockchain Assignment 2" using the RSA private key. The generated signature is displayed in Base64 format.

![Digital Signature Generation](Screenshots/Screenshot%202026-12-18%20125008.webp)

---

### 4. Valid Digital Signature Verification

The original message "Blockchain Assignment 2" and its corresponding digital signature are verified using the RSA public key.

**Result:** Signature is valid.

![Valid Digital Signature](Screenshots/Screenshot%202026-12-18%20125143.webp)

---

### 5. Invalid Digital Signature Verification

The original message is modified from "Blockchain Assignment 2" to "Blockchain Assignment" while using the same digital signature.

The system successfully detects the modified message and rejects the verification.

**Result:** Signature is invalid.

![Invalid Digital Signature](Screenshots/Screenshot%202026-12-18%20125232.webp)

---

### 6. Vehicle Registration

The application successfully registers a vehicle with the following details:

| Field | Details |
|---|---|
| Number Plate | GJ09SD1108 |
| Owner Name | DEEP |
| Model | LAND ROVER DEFENDER |

**Result:** Vehicle registered successfully.

![Vehicle Registration](Screenshots/Screenshot%202026-12-18%20170302.webp)

---

### 7. Vehicle Retrieval

The registered vehicle details are successfully retrieved using the number plate GJ09SD1108.

The system displays the correct number plate, owner name, and vehicle model.

![Vehicle Retrieval](Screenshots/Screenshot%202026-12-18%20170454.webp)

---

### 8. Duplicate Number Plate Prevention

The system prevents duplicate vehicle registration when an existing number plate is entered again with different owner and model details.

**Duplicate Registration Attempt:**

- Number Plate: GJ09SD1108
- Owner Name: MEET
- Model: BMW X8

**Result:** Error: Number plate already registered.

![Duplicate Number Plate Prevention](Screenshots/Screenshot%202026-12-18%20170552.png)

---

### 9. Exit Program

The application exits successfully when the user selects option 6 and displays the "Goodbye!" message.

![Exit Program](Screenshots/Screenshot%202026-12-18%20170606.png)

---

## Execution Results

| Feature | Status |
|---|---|
| Menu-Driven Application | Passed |
| SHA-256 Hash Generation | Passed |
| RSA Public-Private Key Generation | Passed |
| Digital Signature Generation | Passed |
| Valid Signature Verification | Passed |
| Invalid Signature Detection | Passed |
| Vehicle Registration | Passed |
| Vehicle Retrieval | Passed |
| Duplicate Number Plate Prevention | Passed |
| Exit Program | Passed |

## Conclusion

The Cryptography and Blockchain Fundamentals application successfully demonstrates SHA-256 hashing, RSA public-private key generation, digital signature creation and verification, and vehicle registration through a menu-driven Python console application.

The system correctly verifies valid digital signatures, detects invalid signatures, registers and retrieves vehicle details, and prevents duplicate vehicle registrations.

All six menu options have been executed successfully, and the output screenshots demonstrate the working functionality of the application.
