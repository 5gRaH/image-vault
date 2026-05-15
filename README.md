# Image Vault Pro

A zero-server, browser-based image/file encryption vault designed for local use and GitHub Pages deployment.

## Features

- **Client-side only**: files never leave your browser.
- **AES-256-GCM encryption** using the Web Crypto API.
- **PBKDF2 key derivation** with configurable iteration counts.
- **Optional keyfile mode** for stronger protection than password-only encryption.
- **Authenticated metadata** and tamper detection.
- **SHA-256 source and encrypted file fingerprints**.
- **Batch encrypt/decrypt** for images and regular files.
- **Secure filename mode** to hide original filenames inside the encrypted payload.
- **Password strength meter** and security checklist.
- **No build step**: static HTML/CSS/JS, suitable for GitHub Pages.

## Security model

This tool protects files at rest. It does **not** stop screenshots, malware, browser extensions, OS-level thumbnail caches, or someone photographing your screen. For high-sensitivity files, use an offline device and a full-disk/container solution such as VeraCrypt alongside this tool.

## How to run locally

Open `index.html` in a modern browser.

Recommended browsers:

- Chrome / Edge / Brave
- Firefox
- Safari 16+

## GitHub Pages deployment

1. Create a GitHub repository.
2. Upload the project files.
3. Go to **Settings → Pages**.
4. Choose **Deploy from branch**.
5. Select `main` and `/root`.
6. Open the generated Pages URL.

## File format

Encrypted files use `.ivault` format:

```json
{
  "magic": "IVAULT-PRO",
  "version": 2,
  "kdf": "PBKDF2-SHA-256",
  "cipher": "AES-256-GCM",
  "iterations": 1200000,
  "salt": "base64",
  "iv": "base64",
  "payload": "base64"
}
```

The encrypted payload contains authenticated metadata plus the file bytes.

## License

MIT
