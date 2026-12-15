# Cyber-Security
This folder will contain many Python based small cyber security projects
# Python Cybersecurity & Application Security Suite

## Introduction
This repository contains a collection of lightweight, practical Python-based cybersecurity scripts and application security modules designed for offensive reconnaissance, defensive monitoring, and web hardening. Built to demonstrate core security concepts—such as cryptography, network scanning, vulnerability fuzzing, and middleware defense—these standalone tools require minimal setup and can be executed directly from the command line or integrated into web backends[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span). Whether you are auditing network ports, detecting brute-force attacks, or securing Django endpoints, this suite serves as a hands-on security toolkit and learning portfolio[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).

---

## Key Projects & Features

### 1. Network Reconnaissance & Defense
* **Multi-Threaded Port Scanner (`port_scanner.py`):** Rapidly scans target IP addresses or domains (ports 1–1024) using Python's `socket` and `ThreadPoolExecutor` to identify open ports and running services.
* **Subdomain Enumerator (`subdomain_finder.py`):** Performs active reconnaissance by probing target domains against common subdomain wordlists and reporting live HTTP status codes.
* **ARP Spoof Detector (`arp_spoof_alert.py`):** Monitors local ARP tables in real time to detect duplicate MAC addresses and alert users against potential Man-in-the-Middle (MITM) attacks.
* **USB Device Guard (`usb_guard.py`):** Acts as a lightweight Endpoint Detection & Response (EDR) script to log and alert whenever unauthorized USB storage devices are connected.

### 2. Web & Application Security
* **Django Custom Security Middleware:** Implements project-wide defense-in-depth protections—including brute-force protection, rate limiting, API-key header validation, honeypot traps, and HMAC request verification—positioned at the top of Django's middleware stack[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).
* **Directory & Hidden File Buster (`dir_buster.py`):** Discovers exposed administrative panels, backup files, and misconfigured endpoints (e.g., `/.env`, `/admin`) using multi-threaded HTTP requests.
* **XSS & SQLi Vulnerability Fuzzer (`xss_sqli_fuzzer.py`):** Automates basic input fuzzing on URL parameters to detect reflected Cross-Site Scripting (XSS) and SQL error-based injection flaws.
* **SSL/TLS Certificate Auditor (`ssl_cert_auditor.py`):** Inspects target HTTPS certificates using Python's built-in `ssl` module to check expiration dates, issuer details, and weak TLS configurations.

### 3. Cryptography, Secrets & Threat Hunting
* **Encrypted Image Steganography Tool (`stego_tool.py`):** Combines AES-128 encryption (`cryptography.fernet` with SHA-256 key derivation) and Least Significant Bit (LSB) pixel manipulation (`Pillow`) to securely hide and extract secret payloads inside lossless PNG images[span_6](start_span)[span_6](end_span).
* **Sensitive Data & Secret Scanner (`sensitive_data_scanner.py`):** Scans local source code directories using Regular Expressions (Regex) to catch hardcoded passwords, AWS keys, and leaked API tokens.
* **SSH Brute-Force Log Analyzer (`ssh_bruteforce_detector.py`):** Parses server authentication logs to flag and report suspicious IP addresses exceeding failed login thresholds.
* **Credential Breach Checker (`breach_checker.py`):** Uses SHA-1 hashing and the K-Anonymity model to securely verify if a password has been exposed in known data breaches without transmitting the plaintext password.
* **TOTP 2FA Generator (`totp_2fa_generator.py`):** Demonstrates Multi-Factor Authentication (MFA) by generating time-based 6-digit one-time passwords (RFC 6238) from a secret key.

---

## Tech Stack & Requirements
* **Language:** Python 3.x
* **Core Standard Libraries:** `socket`, `ssl`, `hashlib`, `hmac`, `argparse`, `re`, `concurrent.futures`, `subprocess`[span_7](start_span)[span_7](end_span)
* **Third-Party Libraries (for specific modules):** `requests`, `Pillow`, `cryptography`, `Django`[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)

## Disclaimer
> *All tools and scripts in this repository are developed strictly for educational purposes, authorized security auditing, and defensive research. Do not run scanning or fuzzing scripts against targets without explicit permission.*
