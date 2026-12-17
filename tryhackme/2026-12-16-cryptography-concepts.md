# Cryptography Concepts

**TryHackMe - Pre Security** · Attacks and Defenses

The basics of how data is protected and verified - and the distinctions that matter in
web security.

## Encoding is NOT encryption
- **Encoding** (Base64, URL encoding, hex) only changes the *format* of data and is
  reversible by anyone. It provides **no security** - it's for compatibility, not secrecy.

## Hashing
- A **one-way** function producing a fixed-length digest (e.g. SHA-256).
- Used for **integrity** (verify a file/message hasn't changed) and **password storage**
  (store the hash, never the password).
- Add a **salt** (random value) before hashing passwords to defend against rainbow-table
  and precomputation attacks.
- Cannot be reversed - you can only hash a guess and compare the result.

## Encryption
- **Reversible** with a key.
- **Symmetric** - the same key encrypts and decrypts (e.g. AES). Fast; the hard part is
  sharing the key securely.
- **Asymmetric** - a public/private key pair (e.g. RSA). Public key encrypts, private key
  decrypts. Also used for **digital signatures** (sign with the private key, verify with
  the public key).

## TLS (what secures HTTPS)
- Uses **asymmetric** crypto to securely agree on a key, then **symmetric** crypto for the
  actual data transfer - the best of both.

## Takeaways
- Encoding != hashing != encryption - mixing these up is a classic beginner mistake.
- Hashing = integrity and passwords (one-way); encryption = confidentiality (reversible
  with a key).
