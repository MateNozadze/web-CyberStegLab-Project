# CyberStegLab

A hybrid steganography web application and gamified cybersecurity learning platform.

CyberStegLab combines an original steganography tool (**ColorKey Tool**) with an interactive learning environment where users study steganography and cryptography through lessons, quizzes, and CTF-style challenges.

## Why this project

Most existing steganography tools rely on sequential LSB embedding with a static password, which leaves statistical traces and is easy to detect. They also focus only on the technical function and offer no way to learn the concepts. CyberStegLab addresses both problems and adds an offline mode for users who must not depend on external servers.

## ColorKey Tool

The core of the project is a hybrid, three-layer method:

1. **Key generation:** a 256-bit key is derived with SHA-256 from statistical features of the image's RGB pixels combined with the user's password, so every image and password pair produces a different key.
2. **Encryption:** the secret data is encrypted with AES-256-CBC using a random 16-byte IV.
3. **Embedding:** the ciphertext is hidden with **LSB Randomized Trajectory**. A key-dependent pseudo-random sequence chooses which pixels carry the bits, instead of sequential LSB, which makes steganalysis harder.

It supports hiding and extracting both text and arbitrary files. Embedding quality is measured with PSNR.

## Learning platform

- **Lessons:** theory at Beginner, Intermediate, and Advanced levels, with code examples.
- **Challenges:** three-tier CTF challenges (stego, quiz, rgb, password).
- **Gamification:** XP points, achievement badges, and a global leaderboard.
- **Anti-cheat:** correct quiz answers are stored and checked on the server only, and repeated submissions of a solved challenge are blocked.
- **Admin panel:** manage lessons, challenges, and quizzes without recompiling code. Access is protected by Firebase ID token verification.

## USB Portable version

A fully offline version of ColorKey Tool, packaged with Portable Python and all libraries. It runs on any computer without installation or an internet connection, so encryption and embedding happen locally and no data leaves the machine.

## Architecture

A multi-service design in which the services communicate over REST/HTTP.

| Component | Technology |
|---|---|
| Backend API (auth, lessons, challenges, validation) | C# ASP.NET Core, .NET 10 |
| Steganography service | Python, Flask, NumPy, Pillow, Cryptography |
| Frontend | Vanilla JavaScript, HTML5, CSS3 |
| Database and authentication | Firebase Firestore, Firebase Authentication |
| Image storage | Cloudinary |

Design patterns include Strategy (challenge validation by type) and Facade, with dependency injection. The leaderboard is updated in Firestore transactions to avoid race conditions.

## Requirements

- .NET 10 SDK
- Python 3 with Flask, NumPy, Pillow, and Cryptography
- Internet connection (Firebase and Cloudinary), except for the USB Portable version

## Running locally

> Fill in the exact commands and configuration for your repository.

1. Start the ASP.NET Core backend: `<command>`
2. Start the Flask service: `<command>`
3. Open the frontend in a browser: `<url>`

Configure your own Firebase and Cloudinary credentials: `<config file / environment variables>`.

## Possible future work

- A mobile version.
- Deeper testing of ColorKey against ML-based steganalysis.
- Multilingual support and a larger challenge database.

## Context

Created as a university project at Ivane Javakhishvili Tbilisi State University, Computer Science.
