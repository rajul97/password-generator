# Password Generator

**A secure, configurable command-line password generator built on Python's `secrets` module, with unit tests.**

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![CSPRNG](https://img.shields.io/badge/Randomness-secrets_(CSPRNG)-2ea44f?style=flat-square)
![Tests](https://img.shields.io/badge/tests-unittest-informational?style=flat-square)

---

## Features

- Choose the length and whether to include uppercase letters, digits and special characters
- Uses `secrets.choice`, a cryptographically secure random generator (the `random` module is predictable and unsafe for passwords)
- Clear error when every character set is switched off
- No third-party dependencies

## Usage

```bash
git clone https://github.com/rajul97/password-generator.git
cd password-generator/src
python main.py
```

```
Enter password length (default 12): 16
Include uppercase letters? (y/n): y
Include digits? (y/n): y
Include special characters? (y/n): y

Generated Password: %.}A?*u~RAXN.c\3
```

As a library:

```python
from src.generator import generate_password
generate_password(20, use_uppercase=True, use_digits=True, use_special_chars=False)
```

## How strong is it?

Entropy = length × log2(pool size). With all four character sets (94 symbols), a 16-character password carries about **105 bits** of entropy, well beyond practical brute force. NIST SP 800-63B recommends at least 8 characters for user-chosen passwords and supports much longer ones; for generated secrets, 16+ is a sensible default.

## Tests

```bash
python -m unittest discover tests
```

Covers length, inclusion of each requested character set and the empty-set error.

## Project structure

```
password-generator/
├── src/
│   ├── main.py        interactive CLI
│   ├── generator.py   core logic
│   ├── utils.py       yes/no input helper
│   └── config.py      defaults
└── tests/test_generator.py
```

## Roadmap

- [ ] Guarantee at least one character from each selected set
- [ ] Passphrase mode (Diceware-style word lists)
- [ ] `argparse` flags and copy-to-clipboard

---

**[Rajul Gupta](https://github.com/rajul97)** · MSc Cybersecurity, UWTSD London
