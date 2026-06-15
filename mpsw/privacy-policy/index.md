---
title: MPSW Local Vault Privacy Policy
---

# MPSW Local Vault Privacy Policy

Effective date: 2026-06-15

MPSW Local Vault is a Chrome extension for local encrypted password management and encrypted secure notes.

## Single Purpose

MPSW helps the user store, search, back up, recover, and manually fill encrypted credentials and notes that the user creates inside the extension.

## Data The Extension Handles

MPSW may handle these categories of user data:

| Data | Purpose |
| --- | --- |
| Website origins and hosts | Exact Origin matching, record lookup, phishing resistance, and manual fill |
| Usernames and login URLs | Credential record management and manual fill |
| Passwords | Local encrypted storage, manual fill, reveal/copy after local authorization |
| Secure notes | Local encrypted storage and local search when unlocked |
| Tags and record titles | Local organization and search |
| Recovery mnemonic | Local Vault recovery only; shown to the user and never persisted as plaintext |
| Google account authorization token | Optional Google Drive `appDataFolder` encrypted backup |
| Non-sensitive security events | Local diagnostics for lock, fill, backup, recovery, and health checks |

## Local Storage

Credential and note payloads are encrypted locally with AES-256-GCM before storage. IndexedDB stores encrypted records and HMAC host indexes. `chrome.storage.local` stores Vault metadata, KDF parameters, encrypted key bundles, recovery metadata, and backup settings. `chrome.storage.session` stores short-lived unlock state only while the Vault is unlocked.

MPSW does not store plaintext passwords, plaintext secure notes, plaintext recovery mnemonics, or plaintext Vault keys in persistent browser storage.

## Google Drive Backup

Google Drive backup is optional. If the user connects Google Drive, MPSW uses the Chrome `identity` API and the Google Drive `drive.appdata` scope to upload encrypted backup JSON files to the extension's private Google Drive app data folder.

Google Drive receives encrypted backup files and limited metadata such as record counts, app version, timestamps, digest, and backup source. Google Drive does not receive plaintext passwords, plaintext notes, plaintext recovery mnemonics, plaintext Vault keys, or plaintext record payloads from MPSW.

## Data Sharing

MPSW does not sell user data. MPSW does not use user data for advertising, retargeting, credit scoring, or data brokerage. MPSW does not transfer user data to third parties except when the user explicitly enables Google Drive encrypted backup, which is necessary to provide the user-facing backup feature.

## Human Access

The developer does not operate a server that receives or decrypts MPSW Vault contents. The developer cannot read a user's local Vault, passwords, secure notes, recovery mnemonic, or encrypted Google Drive backup contents.

## Limited Use Statement

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Data Retention

Local Vault data remains on the user's device until the user deletes or resets the Vault. Google Drive backup files remain in the user's Google Drive app data folder until the user deletes them through MPSW or Google account controls.

## Security

MPSW uses local encryption, Exact Origin matching, manual fill, local lock controls, recovery mnemonic confirmation, backup restore drills, and security scans to reduce accidental disclosure. No browser extension can protect data against malware or a compromised browser runtime on the user's device.

## Contact

Security issues should be reported without including real passwords, recovery mnemonics, or private backup files.
