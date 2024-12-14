ClatsCracker supports the following algorithms:

**1. Unsalted Hashes:**

* MD5
* SHA1
* SHA256
* SHA512
* SHA3-256
* Scrypt

**2. Salted Hashes:**
* Bcrypt
* Argon2id

This broad support allows testers to handle various real-world scenarios, from legacy systems relying on MD5 or SHA1, to modern, secure environments employing Argon2id or Scrypt.

**Note:** Salted hashes are more secure, and the tool correctly verifies them using their original salt and configuration parameters, unlike simpler scripts that fail to validate salts properly.