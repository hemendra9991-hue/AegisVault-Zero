AegisVault Zero

A demonstration of client-side encrypted file storage using **AES-256-GCM** and **PBKDF2-HMAC-SHA-256**. Files are encrypted in the browser before being stored by an Express server or in the browser's IndexedDB database.

The project demonstrates encryption, authenticated decryption, encrypted file management, and inspection of the encrypted binary format. It is an educational prototype, not a production storage service.

## Features

- Encrypt files in the browser using a password-derived AES-256 key.
- Generate a fresh random salt and IV for every encryption operation.
- Upload, list, download, and delete encrypted files through an Express API.
- Fall back to browser IndexedDB when the backend is unavailable.
- Preview decrypted text, images, and PDFs in the browser, or download the original file.
- Export encrypted `.enc` files.
- Inspect encrypted bytes through hexadecimal and Base64 previews.
- Demonstrate rejection of decryption with an incorrect password.
- Display cryptographic operations in an in-app event log.

## Technology

| Component | Implementation |
| --- | --- |
| Frontend | HTML, React 18, Tailwind CSS, Babel Standalone |
| Cryptography | Browser Web Crypto API |
| Backend | Node.js, Express, Multer, UUID, CORS |
| Server storage | Local encrypted files and a JSON metadata index |
| Browser storage | IndexedDB |

React, ReactDOM, Tailwind, Babel, and Google Fonts load from external services. An internet connection is needed to load these resources. There is no frontend build step.

## Project structure

```text
AegisVault-Zero/
├── package.json
├── README.md
├── backend/
│   ├── package.json
│   └── server.js
└── frontend/
    └── index.html
```

The server automatically creates `public/uploads/` and its `vault-metadata.json` index when needed. These contain runtime data and should not be committed.

**Starting from the submission ZIP:** its `source_code.txt` contains four labelled sections. Save their contents as `package.json`, `backend/package.json`, `backend/server.js`, and `frontend/index.html`, respectively. Omit the bundle title, separator lines, and section headings. The combined text file itself is not an executable project.

## Run locally

### Requirements

- Node.js and npm installed.
- A modern browser with Web Crypto API and IndexedDB support.
- Internet access for the frontend's external resources.

From the project root, install the backend dependencies:

```bash
npm run install:all
```

Start the application:

```bash
npm start
```

Open **http://localhost:5000** in your browser. For development with automatic backend restarts, use:

```bash
npm run dev
```

The default setup needs no API keys, database service, or `.env` file. The server reads an optional `PORT` environment variable, but the frontend assumes port `5000` by default; changing the server port also requires adjusting the frontend API configuration. The listed `dotenv` dependency is not loaded by the current server code.

## Use the vault

1. Open the application and enter a master password of at least six characters. Use a strong, unique password for any meaningful demonstration data.
2. Unlock the interface, then select or drag in a file to encrypt and store it.
3. Select a stored file to inspect its encrypted representation.
4. Preview or download the decrypted file using the same password used to encrypt it.
5. Use **Export .enc Blob** to save the encrypted representation, or delete the stored file when finished.
6. Lock the interface to clear the password from application state and close the decrypted preview.

Unlocking the interface does not authenticate an account or verify the password against existing files. An incorrect password is detected when decryption fails.

When the backend is unavailable, the application uses IndexedDB and seeds three encrypted demonstration files on the first unlock of an empty local vault. Browser storage and server storage are separate; they are not automatically synchronized. Clearing browser site data removes the browser vault.

## Encryption workflow

1. Read the file into browser memory.
2. Generate a random **16-byte salt** and **12-byte IV**.
3. Derive a **256-bit AES key** from the password and salt using **PBKDF2-HMAC-SHA-256 with 100,000 iterations**.
4. Encrypt with **AES-GCM**, producing ciphertext and a **16-byte authentication tag**.
5. Store the following binary payload:

```text
[16-byte salt][12-byte IV][ciphertext][16-byte GCM authentication tag]
```

The encryption overhead is 44 bytes. Decryption reads the stored salt and IV, derives the key again from the supplied password, and verifies the GCM tag before returning plaintext.

The application does not intentionally send the password or derived key to the backend. Original filenames, MIME types, sizes, and upload timestamps are visible to the server. File contents are encrypted; metadata is not.

## Backend API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Check backend availability |
| POST | `/api/upload` | Upload an encrypted blob using multipart field `file`, with optional `fileName` and `mimeType` fields |
| GET | `/api/files` | List stored file metadata |
| GET | `/api/files/:fileId` | Retrieve one file's metadata |
| GET | `/api/download/:fileId` | Download an encrypted blob |
| DELETE | `/api/files/:fileId` | Delete a blob and its metadata |

The backend accepts encrypted uploads up to 100 MiB. The frontend also checks a 100 MiB original-file limit; a file exactly at that limit can exceed the backend limit after the 44-byte encryption overhead is added.

## Limitations

- **No backend authentication or per-user access control.** Anyone who can reach the API can list, download, or delete stored files. Use this prototype locally with demonstration data.
- The backend uses the local filesystem; Google Drive and other hosted storage integrations are not implemented.
- Exporting `.enc` files is supported, but there is no dedicated interface for importing and decrypting previously exported encrypted files. Uploading one through the normal upload flow encrypts it again.
- Password recovery is not implemented. Losing the encryption password means losing access to the file contents.
- Files are processed in memory; large files can consume substantial browser memory.
- Clearing React state does not guarantee secure erasure of passwords or plaintext from browser memory.
- External frontend scripts execute within the application page. This prototype does not protect against compromised frontend code or a compromised device.
- Web Crypto requires a secure browser context. Localhost is suitable for local use; remote hosting requires HTTPS and additional deployment work.
- Automated tests and a dependency lockfile are not included in the supplied source bundle. The source was inspected for this README; runtime behavior has not been independently verified.

## Repository hygiene

Exclude `node_modules/`, `public/uploads/`, private `.env` files, credentials, logs, and personal data from version control. Commit a dependency lockfile after generating and reviewing it. Reports and slides can optionally be kept under `docs/`; a demonstration video can be linked from this README.

## License

No license was included in the supplied project bundle. Add a `LICENSE` file to state the intended permissions for reuse and distribution.
