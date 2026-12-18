# Voting Management System on a Simple Blockchain

A menu-driven Python console application for registering candidates and voters, casting votes, and storing vote transactions in a SHA-256 hash-linked blockchain.

## Requirements

- Python 3.8 or newer
- No external packages required

## Run

```bash
python main.py
```
## Menu

1. Add Candidate
2. Add Voter
3. Cast Vote
4. Print Blockchain
5. Validate Chain
6. Exit

The menu repeats until Exit is selected. IDs are case-insensitive and cannot be duplicated. Unregistered voters, unknown candidates, empty inputs and repeat votes are rejected.

## Example
Register candidate `C001` (Rahul) using option 1. Register voter `V001` (Raj) using option 2. Choose option 3 and enter both IDs. Option 4 displays the genesis block and vote block, including timestamps, transactions and full hashes. Option 5 checks block hashes and previous-hash links. A second vote by V001 is rejected.

## Architecture

- `Candidate` and `Voter`: entity records.
- `Block`: transaction, timestamp, index, previous hash and SHA-256 hash.
- `Blockchain`: genesis block, append, display and integrity validation.
- `VotingSystem`: registration, voting rules and menu loop.

## Tests

```bash
python -m unittest -v
```

Tests cover duplicate IDs, successful votes, repeat voting, unknown IDs, empty inputs, genesis integrity, tampering, broken links and the menu loop.

## Limitations

This is an educational prototype, not a secure election system. Data is stored in memory and resets when the application exits. Admin menu actions are not authenticated, votes are not anonymous, and there is no distributed consensus. A party able to rewrite and rehash the entire chain could evade local hash validation.

## Output Screenshots

The following screenshots demonstrate the successful execution of the Blockchain Voting Management System.

### 1. Main Menu

The application displays six menu options for managing candidates, voters, voting, and blockchain operations.

![Main Menu](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122348.webp)

---

### 2. Add Candidate

Candidate DEEP with Candidate ID C001 is registered successfully.

![Add Candidate](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122429.webp)

---

### 3. Add Voter

Voter MEET with Voter ID V001 is registered successfully.

![Add Voter](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122516.webp)

---

### 4. Cast Vote

Voter V001 successfully casts a vote for Candidate C001. A new block containing the vote transaction is added to the blockchain.

![Cast Vote](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122637.webp)

---

### 5. Double Voting Prevention

The system prevents the same voter from voting again.

**Result:** Error: Voter has already voted!

![Double Voting Prevention](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122707.webp)

---

### 6. Print Blockchain

The system displays the Genesis Block and vote transaction block, including timestamps, transaction details, previous hashes, and current SHA-256 hashes.

![Print Blockchain](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122759.webp)

---

### 7. Validate Blockchain

The system checks the integrity of the blockchain and verifies the linked hashes.

**Result:** Blockchain is valid!

![Validate Blockchain](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122837.webp)

---

### 8. Exit Program

The application exits successfully by displaying the "Goodbye!" message.

![Exit Program](Assignment%201%20Screenshot/Screenshot%202026-12-18%20122854.webp)

---

## Execution Results

| Feature | Status |
|---|---|
| Menu-Driven Application | Passed |
| Candidate Registration | Passed |
| Voter Registration | Passed |
| Vote Casting | Passed |
| Double Voting Prevention | Passed |
| Blockchain Printing | Passed |
| Blockchain Validation | Passed |
| Exit Program | Passed |

## Conclusion

The Blockchain Voting Management System successfully demonstrates candidate registration, voter registration, vote casting, double-voting prevention, blockchain storage, SHA-256 hashing, and blockchain validation through a menu-driven Python console application.

All six menu options have been executed successfully, and the output screenshots demonstrate the working functionality of the system.
