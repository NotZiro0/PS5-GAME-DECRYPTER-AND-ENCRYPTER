# 🔐 PS5 FILE DECRYPTER AND ENCRYPTER

**Developed by ZIRO**

A browser-based PlayStation 5 file encryption, decryption and inspection utility.

## 🚀 About

PS5 FILE DECRYPTER AND ENCRYPTER is a lightweight web application designed to inspect supported save files, identify encrypted and decrypted file formats, and process files using password-based encryption.

The application features a modern dark interface with drag-and-drop file handling and automatic processing.

## ✨ Features

- 🔒 AES-256-GCM file encryption.
- 🔓 Decryption of files using the application's custom encryption format.
- 🔍 Automatic encrypted/decrypted format detection.
- 📦 ZIP archive inspection using JSZip.
- 🎮 PS5 save metadata inspection.
- 🖼️ Save icon preview.
- 📁 Drag-and-drop file uploads.
- 🔑 Custom encryption passphrases.
- 📥 Automatic file downloads.
- 📊 File size and format information.

## 🛠️ Technologies

- HTML5
- JavaScript
- Tailwind CSS
- Web Crypto API
- JSZip

## ▶️ How to Use

1. Download or clone this repository.
2. Open `run.html` in a modern web browser.
3. Enter your encryption key or passphrase.
4. Select or drag a supported file into the upload area.
5. Allow the application to inspect and process the file.
6. Download the resulting file.

## 🔐 Encryption Information

The application uses:

- AES-256-GCM
- PBKDF2
- SHA-256
- Random 16-byte salts
- Random 12-byte initialization vectors

The encrypted output uses a custom `PS5ENC` file header.

**Important:** This is ZIRO's own encryption format, not Sony's native PS5 encryption. It does not bypass PlayStation security or generate Sony-compatible encrypted save files.

## ⚠️ Disclaimer

This is an independent project developed by ZIRO.

It is not affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment, PlayStation or Rockstar Games.

Always keep backups of your original files.

## 👨‍💻 Developer

**ZIRO**

Project: PS5 FILE DECRYPTER AND ENCRYPTER

Platform: Web Browser

Status: In Development

---

⭐ If you like the project, consider giving the repository a star!

**Developed by ZIRO.**
