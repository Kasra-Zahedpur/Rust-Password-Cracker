# Rust SHA-256 Password Cracker

A simple command-line tool written in Rust that attempts to "crack" a SHA-256 hash using a dictionary (wordlist) attack. It reads passwords line-by-line from a wordlist, hashes each one, and compares it against the target hash.

> ⚠️ **Educational use only.** This tool is intended for learning about hashing, dictionary attacks, and password security. Only use it against hashes and systems you own or have explicit permission to test.

## Features

- Dictionary-based SHA-256 cracking
- Reads candidate passwords from a plain-text wordlist
- Prints each attempt and hash comparison to the console
- Reports the number of attempts taken to find a match

## Prerequisites

- [Rust and Cargo](https://www.rust-lang.org/tools/install) installed
- The [`sha2`](https://crates.io/crates/sha2) crate (add to `Cargo.toml` dependencies)

```toml
[dependencies]
sha2 = "0.10"
```

## Project Structure

```
.
├── Cargo.toml
├── src
│   ├── main.rs
│   └── passwordlist.txt   # Wordlist used for the dictionary attack
```

## Usage

Build and run the project with Cargo, passing the target SHA-256 hash as an argument:

```bash
cargo run <sha256_hash>
```

### Example

```bash
cargo run 5f4dcc3b5aa765d61d8327deb882cf99
```

The program will:

1. Load `src/passwordlist.txt`
2. Hash each password with SHA-256
3. Compare it to the provided hash
4. Print `Password hash found after N attempts! <password> hashes to <hash>!` if a match is found, or `Password hash not found!` if the wordlist is exhausted

## How It Works

1. Parses the target hash from the command-line arguments.
2. Opens the wordlist file (`src/passwordlist.txt`) and reads it line by line.
3. For each candidate password, computes its SHA-256 digest and formats it as a hex string.
4. Compares the computed hash to the target hash.
5. Stops and reports success on a match, or reports failure once the list is exhausted.

## Wordlist

The included `passwordlist.txt` contains common/weak passwords (e.g. `123456`, `password`, `qwerty`) commonly found in leaked password dumps. Feel free to swap in a larger wordlist (like [`rockyou.txt`](https://github.com/danielmiessler/SecLists)) for more thorough testing.

## Limitations

- Only supports SHA-256 (no salting, no other hash algorithms)
- Cracking speed is limited by wordlist size — unsalted brute force beyond the dictionary is not implemented
- Single-threaded; performance could be improved with parallel hashing (e.g. via `rayon`)

## Disclaimer

This project is for educational and authorized security-testing purposes only. Do not use it to attempt to access accounts or systems without proper authorization. The author is not responsible for misuse of this tool.

## License

[MIT](LICENSE)
