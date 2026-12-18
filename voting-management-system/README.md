# Voting Management System on a Simple Blockchain

## Project Overview

A menu-driven Python console application for registering candidates and voters, casting votes, and storing vote transactions in a SHA-256 hash-linked blockchain.

This project demonstrates fundamental blockchain concepts, including transaction storage, cryptographic hashing, block linking, data integrity validation, and double-voting prevention.

## Features

- Add and manage candidates.
- Add and manage voters.
- Cast votes for registered candidates.
- Prevent duplicate candidate IDs.
- Prevent duplicate voter IDs.
- Prevent double voting.
- Store vote transactions in blockchain blocks.
- Generate SHA-256 hashes.
- Display blockchain contents.
- Validate blockchain integrity.
- Menu-driven console interface.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Hashlib | SHA-256 hash generation |
| JSON | Transaction data serialization |
| Dataclasses | Entity and block representation |
| Datetime | Block timestamp generation |
| Unittest | Automated testing |
| GitHub | Source code management |

## Requirements

- Python 3.8 or newer.
- No external packages required.
- VS Code or any Python-compatible IDE.

## How to Run

Open the project folder in VS Code and execute the following command in the terminal:

```bash
python main.py
```

## Menu Options

| Option | Operation |
|---|---|
| 1 | Add Candidate |
| 2 | Add Voter |
| 3 | Cast Vote |
| 4 | Print Blockchain |
| 5 | Validate Chain |
| 6 | Exit |

The menu repeats until the user selects the Exit option.

IDs are case-insensitive and cannot be duplicated. Unregistered voters, unknown candidates, empty inputs, and repeat votes are rejected.

## Project Structure

```text
voting-management-system/
│
├── main.py
├── test_voting.py
├── README.md
│
└── Assignment 1 Screenshot/
    ├── Screenshot 2026-12-18 122348.webp
    ├── Screenshot 2026-12-18 122429.webp
    ├── Screenshot 2026-12-18 122516.webp
    ├── Screenshot 2026-12-18 122637.webp
    ├── Screenshot 2026-12-18 122707.webp
    ├── Screenshot 2026-12-18 122759.webp
    ├── Screenshot 2026-12-18 122837.webp
    └── Screenshot 2026-12-18 122854.webp
```

## System Architecture

- **Candidate:** Stores candidate ID and candidate name.
- **Voter:** Stores voter ID, voter name, and voting status.
- **Block:** Stores transaction details, timestamp, block index, previous hash, and SHA-256 hash.
- **Blockchain:** Creates the genesis block, adds new blocks, displays blockchain contents, and validates blockchain integrity.
- **VotingSystem:** Manages candidate registration, voter registration, voting rules, and the menu loop.

## Example Execution

| Entity | ID | Name |
|---|---|---|
| Candidate | C001 | DEEP |
| Voter | V001 | MEET |

The voter V001 casts a vote for candidate C001. The system creates a new blockchain block containing the vote transaction.

A second voting attempt by the same voter is rejected.

## Output Screenshots

The following screenshots demonstrate the actual execution of all six menu options and the double-voting prevention feature.

### 1. Main Menu

The application starts successfully and displays all six menu options for candidate registration, voter registration, voting, and blockchain operations.

![Main Menu](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122348.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122348.webp)

---

### 2. Add Candidate

The administrator registers a new candidate using menu option 1.

| Field | Value |
|---|---|
| Candidate ID | C001 |
| Candidate Name | DEEP |

**Output:** Candidate added successfully!

![Add Candidate](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122429.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122429.webp)

---

### 3. Add Voter

The administrator registers a new voter using menu option 2.

| Field | Value |
|---|---|
| Voter ID | V001 |
| Voter Name | MEET |

**Output:** Voter added successfully!

![Add Voter](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122516.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122516.webp)

---

### 4. Cast Vote

The registered voter casts a vote using menu option 3.

| Field | Value |
|---|---|
| Voter ID | V001 |
| Candidate ID | C001 |
| Candidate Name | DEEP |

The vote transaction is successfully stored in a new blockchain block.

**Output:** Vote cast successfully! New block added.

![Cast Vote](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122637.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122637.webp)

---

### 5. Double Voting Prevention

The same voter attempts to vote again using voter ID V001.

The system detects that the voter has already voted and rejects the duplicate voting attempt.

**Output:** Error: Voter has already voted!

![Double Voting Prevention](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122707.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122707.webp)

---

### 6. Print Blockchain

Menu option 4 displays the complete blockchain contents.

The output includes:

- Genesis Block (Block 0).
- Vote Transaction Block (Block 1).
- Block timestamps.
- Transaction details.
- Previous block hashes.
- Current SHA-256 hashes.

The previous hash of Block 1 matches the hash of Block 0, demonstrating the hash-linked blockchain structure.

![Print Blockchain](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122759.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122759.webp)

---

### 7. Validate Blockchain

Menu option 5 validates the integrity of the blockchain by checking block hashes and previous-hash links.

The system confirms that the blockchain is valid.

**Output:** Blockchain is valid!

![Validate Blockchain](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122837.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122837.webp)

---

### 8. Exit Program

Menu option 6 terminates the application successfully.

**Output:** Goodbye!

![Exit Program](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122854.webp)

[View Full Screenshot](./Assignment%201%20Screenshot/Screenshot%202026-12-18%20122854.webp)

---

## Execution Results

| Sr. No. | Feature | Result |
|---|---|---|
| 1 | Main Menu | Passed |
| 2 | Candidate Registration | Passed |
| 3 | Voter Registration | Passed |
| 4 | Vote Casting | Passed |
| 5 | Double Voting Prevention | Passed |
| 6 | Blockchain Printing | Passed |
| 7 | Blockchain Validation | Passed |
| 8 | Exit Program | Passed |

All six menu options and the double-voting prevention feature have been demonstrated successfully through actual program execution.

## Automated Testing

Run the automated unit tests using the following command:

```bash
python -m unittest -v
```

The test cases cover:

- Duplicate candidate IDs.
- Duplicate voter IDs.
- Successful vote casting.
- Double-voting prevention.
- Unknown candidate IDs.
- Unknown voter IDs.
- Empty input validation.
- Genesis block integrity.
- Blockchain tampering detection.
- Broken hash links.
- Menu loop functionality.

## Limitations

This project is an educational blockchain prototype and is not intended for real-world elections.

- Data is stored in memory and resets when the application exits.
- Administrator actions are not authenticated.
- Votes are not anonymous.
- Distributed consensus is not implemented.
- A party able to rewrite and rehash the entire chain could evade local hash validation.

## Future Enhancements

- Permanent database storage.
- Administrator and voter authentication.
- Graphical user interface.
- Election result dashboard.
- Anonymous voting mechanisms.
- Distributed blockchain network.

## Conclusion

The Voting Management System on a Simple Blockchain successfully demonstrates the fundamental concepts of blockchain technology using Python.

The application supports candidate registration, voter registration, vote casting, double-voting prevention, SHA-256 hashing, blockchain storage, and blockchain integrity validation.

All six menu options have been executed successfully, and the included output screenshots demonstrate the working functionality of the system.

## GitHub Repository

[View Voting Management System Project](https://github.com/sifra-100/BlockChain/tree/main/voting-management-system)
