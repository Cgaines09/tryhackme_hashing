# tryhackme_hashing
Hashing is the process of converting data into a fixed-length string of characters called a hash using a mathematical algorithm. This TryHackMe section covers how hashing is used to verify data integrity, securely store passwords, identify files, and understand common hashing algorithms such as MD5, SHA-1, and SHA-256.
# Hashing - TryHackMe

## Overview

This repository contains my notes, exercises, and completed tasks from the **TryHackMe Hashing** module. The room introduces the fundamentals of hashing, how hash functions work, and their importance in cybersecurity for ensuring data integrity, password security, digital forensics, and authentication.

---

## Learning Objectives

* Understand what hashing is
* Learn the properties of cryptographic hash functions
* Compare common hashing algorithms
* Verify file integrity using hashes
* Understand password hashing concepts
* Recognize the differences between hashing, encryption, and encoding

---

## What is Hashing?

Hashing is the process of converting data of any size into a fixed-length value called a **hash** or **digest** using a mathematical algorithm.

A good cryptographic hash function should:

* Produce the same output for the same input
* Be deterministic
* Generate a fixed-length output
* Be one-way (cannot be reversed)
* Be resistant to collisions
* Produce significantly different hashes for small input changes (Avalanche Effect)

---

## Common Hashing Algorithms

| Algorithm | Output Size | Status      | Common Uses                                  |
| --------- | ----------: | ----------- | -------------------------------------------- |
| MD5       |     128-bit | Insecure    | File verification, legacy systems            |
| SHA-1     |     160-bit | Deprecated  | Legacy integrity checks                      |
| SHA-256   |     256-bit | Secure      | Digital signatures, certificates, blockchain |
| SHA-512   |     512-bit | Secure      | High-security applications                   |
| bcrypt    |    Variable | Secure      | Password hashing                             |
| Argon2    |    Variable | Recommended | Modern password hashing                      |

---

## Hashing vs Encryption

| Hashing                         | Encryption                          |
| ------------------------------- | ----------------------------------- |
| One-way process                 | Two-way process                     |
| Cannot be reversed              | Can be decrypted with a key         |
| Used for integrity verification | Used to protect confidential data   |
| No decryption key               | Requires encryption/decryption keys |

---

## Common Uses of Hashing

* Password storage
* File integrity verification
* Digital signatures
* Malware identification
* Blockchain technology
* Certificate verification
* Data integrity checks

---

## Important Concepts

### Collision

A **collision** occurs when two different inputs produce the same hash value. Strong cryptographic hash functions are designed to make collisions extremely difficult to find.

### Avalanche Effect

Changing even a single character in the input should produce a completely different hash.

Example:

```text
Hello
→ 185f8db32271fe25f561a6fc938b2e264306ec304eda518007d1764826381969

hello
→ 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

Although the words differ by only one letter, the resulting hashes are completely different.

### Salting

A **salt** is random data added to a password before hashing. Salting helps protect against rainbow table attacks and prevents identical passwords from producing identical hashes.

---

## Tools Used

* md5sum
* sha1sum
* sha256sum
* hashcat
* John the Ripper
* CyberChef

---

## Skills Gained

* Understanding cryptographic hashing
* Comparing common hash algorithms
* Verifying file integrity
* Recognizing weak and strong hashing algorithms
* Understanding password security best practices
* Using hashing tools in cybersecurity workflows

---

## Platform

* **TryHackMe**
* Cyber Security Fundamentals
* Cryptography
* Hashing
