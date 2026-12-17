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
