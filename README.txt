# Ganjeh — Offline Password Manager

**Ganjeh** is a personal, fully offline password manager built with vanilla HTML, CSS, and JavaScript.

It securely stores passwords locally in an encrypted vault, without requiring an account, backend, database, or internet connection.

## ✨ Features

- **Fully Offline:** Works locally without external services or network requests.
- **Strong Encryption:** AES-256-GCM encryption using the Web Crypto API.
- **Secure Key Derivation:** PBKDF2-HMAC-SHA256 with 600,000 iterations.
- **Password Management:** Add, edit, delete, duplicate, and favorite entries.
- **Search:** Quickly find saved credentials.
- **Automatic Lock:** Locks the vault after inactivity or when the window remains hidden.
- **Clipboard Protection:** Automatically clears copied passwords after a configurable timeout.
- **Encrypted Backups:** Create and manage encrypted backup files.
- **Backup Recovery:** Validate and restore previous vault versions.
- **Version History:** Keep up to 10 previous encrypted versions in browser storage.
- **CSV Import & Export:** Transfer password entries between applications.
- **No External Dependencies:** All HTML, CSS, and JavaScript are contained in a single file.

## 🔐 Security

Ganjeh uses modern browser cryptography and several security measures:

| Component | Implementation |
|---|---|
| Encryption | AES-256-GCM |
| Key Derivation | PBKDF2-HMAC-SHA256 |
| PBKDF2 Iterations | 600,000 |
| Salt | Random 128-bit |
| Initialization Vector | Random 96-bit |
| Authentication Tag | 128-bit |
| Key Storage | Non-extractable CryptoKey |
| Content Security Policy | Strict CSP |
| XSS Protection | Safe text rendering with `textContent` |

The master password is never stored by the application.

**Important:** If you lose your master password, your encrypted vault cannot be recovered.

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/alireza-oman-2/password-manager.git
   ```

2. Open the project directory.

3. Open `index.html` in a modern browser such as Google Chrome or Microsoft Edge.

4. Select **Create New Vault**.

5. Set a strong master password (at least 12 characters).

6. Save your encrypted vault and create a separate backup.

No installation, backend, or internet connection is required.

## 🌐 Browser Compatibility

- **Google Chrome / Microsoft Edge:** Supports direct local file access through the File System Access API.
- **Firefox:** Uses browser storage and manual file downloads as an alternative.

Some browser features may behave differently depending on the browser and its security restrictions.

## 💾 Backup & Recovery

Ganjeh provides several backup options:

- Create encrypted backup files.
- Link a separate backup file for automatic updates.
- Export an encrypted vault for another computer.
- Validate backup integrity before restoration.
- Restore previous encrypted versions.

For better data protection, follow the **3-2-1 backup rule**:

- Keep 3 copies of your data.
- Use 2 different storage types.
- Keep 1 copy in a separate physical location.

## ⚠️ Security Limitations

Ganjeh is a browser-based password manager, not a native operating-system application.

- It cannot protect passwords from malware or keyloggers running on your computer.
- Browser memory may temporarily retain sensitive data.
- Clipboard history may preserve copied passwords.
- Losing the master password means permanent loss of access.
- The application has not undergone an independent security audit.

Always use a strong master password and keep encrypted backups in separate locations.

## 🛠️ Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Web Crypto API
- IndexedDB
- File System Access API

## 📄 License

No license has been specified yet.

---

**Ganjeh** — Your passwords, encrypted and stored locally.
