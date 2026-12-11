	MutedDrop Crypto Engine
MutedDrop is a browser-based file transfer system. The sender encrypts file contents and filenames locally, and the recipient decrypts them locally with a passphrase shared through a separate channel. The storage API handles ciphertext and the metadata needed to route and expire transfers.
This repository is intended for review of the browser cryptography and the transfer protocol. Its scope is the main-thread JavaScript encryption and decryption engine and a documented reference API for encrypted envelopes. The WordPress interface and production deployment, telemetry and alerting remain outside this scope.
	How a transfer works
 1.	The sender's browser generates a six-word passphrase and encrypts each file separately. A multi-file transfer uses one passphrase with a fresh random salt for each file.
 2.	The browser uploads the encrypted envelopes. The API validates their structure and publishes a manifest after it has stored every envelope in the transfer.
 3.	The sender shares the transfer link and passphrase through separate channels. The recipient fetches the manifest and envelopes, then authenticates and decrypts each file in the browser. The production receiver assembles a ZIP locally for transfers with multiple files.
Cryptographic design
Component
Envelope v1
Passphrase
Six independent draws from EFF's 7,776-word list, using browser randomness and rejection sampling. Passphrase input is NFC-normalised and UTF-8 encoded before key derivation.
Key derivation
libsodium Argon2id v1.3 derives 32 bytes using a fresh 16-byte salt per file, an operation limit of 3 and a memory limit of 64 MiB.
Key separation
Web Crypto HKDF-SHA-256 derives separate 256-bit keys for the inner AES layer, the ChaCha layer and the outer AES layer.
Record encryption
AES-256-GCM → IETF ChaCha20-Poly1305 → AES-256-GCM. Decryption reverses that order. Each layer adds a 16-byte authentication tag, for 48 bytes of overhead per record.
Nonces
Each layer has an independently generated 8-byte nonce prefix per file, followed by the zero-based record index as a 4-byte unsigned big-endian integer.
Record size
At most 1 MiB of plaintext per record. An empty plaintext still produces one authenticated record.

The canonical context is the UTF-8 encoding of JavaScript's compact JSON.stringify output for the following ordered array. Salt and nonce prefixes are lowercase hexadecimal strings.
["MutedDrop", version, suite, kdf, operations, memoryBytes, chunkBytes,  plaintextBytes, salt, noncePrefix1, noncePrefix2, noncePrefix3]
SHA-256 of that context is the HKDF salt. The HKDF info labels are the UTF-8 strings MutedDrop/v1/inner-aes, MutedDrop/v1/middle-chacha and MutedDrop/v1/outer-aes. Each layer authenticates the canonical context followed by the 4-byte big-endian record index as additional authenticated data.
The browser needs Web Crypto in a secure context. The implementation yields between records to let the interface update. A synchronous Argon2id derivation can briefly occupy the main thread.
	Wire format
All lengths and counts below are unsigned 32-bit big-endian integers. Binary uploads use Content-Type: application/octet-stream.
	Encrypted file envelope
u32 metadata_length metadata_length bytes of UTF-8 JSON ciphertext records in order
The outer JSON uses nine fields.
Field
Value or format
version
1
suite
AES-256-GCM/ChaCha20-Poly1305-IETF/AES-256-GCM
kdf
Argon2id-v19
operations
3
memoryBytes
67108864
chunkBytes
1048576
plaintextBytes
Length of the plaintext, including the inner filename header when present
salt
16 bytes encoded as 32 lowercase hexadecimal characters
noncePrefixes
Three 8-byte prefixes encoded as lowercase hexadecimal strings, in layer order

The outer metadata is limited to 4,096 bytes. Ciphertext length is plaintextBytes + 48 × max(1, ceil(plaintextBytes / chunkBytes)).
For named files, the encrypted plaintext starts with the eight-byte marker MDNAME1\0 (seven ASCII characters and a NUL byte), then a 4-byte filename length, the UTF-8 filename and the original file bytes. Filenames are limited to 1,024 UTF-8 bytes. The legacy receiver also accepts earlier envelopes without a filename header and assigns a fallback name.
	Multi-file batch
u32 file_count repeat file_count times:     u32 envelope_length     envelope_length bytes of one encrypted file envelope
The batch format accepts 1–32 envelopes. The combined plaintext limit is 100,000,000 bytes, including encrypted filename headers. Each envelope length covers its own metadata length field, metadata and ciphertext. The receiver obtains each envelope separately through the API.
	API routes
Method and path
Response
POST /upload
Legacy single-envelope upload. Returns 201 with fileId and downloadUrl.
GET /download/:fileId
Returns the legacy encrypted envelope.
POST /v2/transfers
Accepts a framed batch. Returns 201 with its manifest.
GET /v2/transfers/:transferId
Returns the JSON manifest with transferId, expiresAt and files. Each file entry contains fileId and encryptedBytes, the complete envelope size.
GET /v2/transfers/:transferId/files/:fileId
Returns the encrypted envelope for a file listed in the manifest.

The v2 transfer ID contains the upload start time in Unix milliseconds and a random UUID. Files in a batch share the same expiry. The retention window defaults to 24 hours, after which the API blocks new downloads and a background sweep removes expired objects. An expired request can return 410 Gone. An unavailable object may return 404 Not Found.
	Security model
Under normal operation the server receives ciphertext and outer metadata, while the original filenames, file contents, passphrases and decryption keys remain on the client side of the transfer service. The server can observe transfer IDs, timing, file counts, envelope lengths, outer headers and ordinary connection metadata. The manifest is readable by the API.
Treat transfer links as bearer credentials for the encrypted envelopes. A party with a copy can attempt offline passphrase guesses. The design assumes trusted sender and recipient devices and genuine client code. A compromised device or malicious page script can access plaintext or passphrases. Expiry limits access through the service. Copies already downloaded remain with whoever saved them.
The cascade, framing and browser integration need independent security review. The README describes the implementation and its trust assumptions.
	Licence
The project licence will be added before publication. Redistributed dependencies and the wordlist retain their applicable licence notices.
