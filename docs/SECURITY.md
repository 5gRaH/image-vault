# Security Notes

Image Vault Pro is designed for local encryption and decryption in the browser.

## What it protects

- Local image and file contents after encryption
- Accidental cloud upload of readable source files
- Casual inspection of files without the password/keyfile
- Tampering with encrypted files through AES-GCM authentication failure

## What it cannot protect

- Screenshots, screen recording, camera photos
- Malware, malicious extensions, compromised browsers
- OS thumbnails, recent files, cloud sync caches
- Weak passwords
- Password reuse across leaked accounts

## Recommended settings

- KDF profile: Paranoid for important files
- Password: 16+ characters, unique, random
- Keyfile: enabled for high-value files
- Secure filename mode: enabled when sharing encrypted files
