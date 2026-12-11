<div align="center">

# ⚡ YukPin

### Encrypted file sharing that ends with a single PIN.

**PIN 하나로 끝나는 암호화 파일 전송**

Encrypted in your browser · Deleted after download · Free · No sign-up · No app

<br>

[![Website](https://img.shields.io/badge/Website-yukpin.kr-FF9500?style=for-the-badge&logo=googlechrome&logoColor=white)](https://yukpin.kr)
[![Encryption](https://img.shields.io/badge/Encryption-End--to--End-1F2A44?style=for-the-badge&logo=letsencrypt&logoColor=white)](#-security)
[![Price](https://img.shields.io/badge/Price-Free-1F2A44?style=for-the-badge)](#-faq)
[![Language](https://img.shields.io/badge/Language-한국어_|_English-FF9500?style=for-the-badge)](https://yukpin.kr)

<br>

**[🌐 Try YukPin](https://yukpin.kr)** &nbsp;•&nbsp;
**[✨ Project page](https://hariom-jbnu.github.io/yukpin/)** &nbsp;•&nbsp;
**[📥 Receive a file](https://yukpin.kr/receive)** &nbsp;•&nbsp;
**[📖 Guide](https://yukpin.kr/guide)** &nbsp;•&nbsp;
**[❓ FAQ](https://yukpin.kr/faq)**

<br>

<img src="docs/yukpin-how-it-works.gif" alt="Animated overview: files are encrypted in the sender's browser, uploaded, shared with a PIN, then downloaded and decrypted in the receiver's browser" width="860">

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [Features](#-features)
- [How It Works](#-how-it-works)
- [Architecture](#-architecture)
- [Security](#-security)
- [FAQ](#-faq)
- [About This Repository](#-about-this-repository)
- [License](#-license)

---

## 🧭 Overview

**YukPin** moves a file or note from one device to another in three steps:

1. **Upload** a file or write a note at [yukpin.kr](https://yukpin.kr).
2. **Share** the 6-character PIN, the link or the QR code.
3. **Receive** it on any device by entering the PIN.

Everything is **encrypted in your browser before it is uploaded**. The server stores only data it cannot read, and the share is **deleted automatically** once it has been downloaded or has expired.

It's free, needs no account and no app, and works in any browser on a PC, iPhone or Android phone.

---

## 😩 The Problem

Sending one file to one person, or to your own laptop, still takes too many steps and leaves too much behind.

<div align="center">
<img src="docs/the-problem.png" alt="Six everyday file-sharing problems" width="900">
</div>

<br>

| # | Pain point | What happens today |
|:-:|---|---|
| 1 | **Too many steps** | Find the contact, pick an app, attach, send, then open it on the other side. |
| 2 | **Who can access your file?** | One wrong tap and the file goes to the wrong person. |
| 3 | **Files left behind** | Shared files stay in the cloud long after anyone needs them. |
| 4 | **Links can leak** | "Anyone with the link" also means anyone who *finds* the link. |
| 5 | **Another login** | Signing in to email or cloud storage on a shared PC just to get one PDF. |
| 6 | **No cable** | Moving something from phone to laptop shouldn't need a cable. |

---

## 💡 The Solution

> **Same needs. A simpler way.**

<div align="center">
<img src="docs/the-solution.png" alt="How YukPin solves everyday file-sharing problems" width="900">
</div>

<br>

| # | Use case | With YukPin |
|:-:|---|---|
| 1 | **One tap. Done.** | Forward a document to the YukPin bot and get a PIN instantly. |
| 2 | **Share instantly** | Share Wi-Fi details or meeting links with a PIN. |
| 3 | **Copy here, use there** | Move notes, snippets and URLs between phone and desktop. |
| 4 | **Print without the hassle** | Send a file to a printing PC without signing in to email. |
| 5 | **No extra login** | Get your file without creating another account. |
| 6 | **No cable? No problem.** | Share between any devices that have a browser. |

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

#### 🔒 End-to-end encrypted
Files are locked on your device and unlocked only on the receiver's device.

#### 🔢 Share by PIN, link or QR
A 6-character PIN (letters and numbers, not case-sensitive), or a link or QR code.

#### 📁 Files and notes
Send one file, several files at once, or a text note.

#### 🔑 Optional password
Add a password on top of the PIN for an extra layer of protection.

#### 🤖 Messenger bot
Forward a file to the YukPin bot and get a PIN back in the chat.

</td>
<td width="50%" valign="top">

#### ⏳ You choose when it expires
Keep a share for 5 min, 15 min, 1 hour, 6 hours or 24 hours. The default is 15 minutes.

#### 🔁 You choose how many downloads
Allow 1, 2, 5 or 10 downloads. The default is 1, so the file is deleted as soon as it's received.

#### 📦 Up to 100 MB
Large files transfer reliably, even on unstable connections.

#### 🛡️ Abuse protection
Built-in protection against bots and PIN guessing.

#### 🌐 Any device, two languages
Works in any modern browser, in Korean and English.

</td>
</tr>
</table>

---

## ⚙️ How It Works

### At a glance

```mermaid
flowchart LR
    subgraph Sender["📤 Sender"]
        A[Select files] --> B[Encrypt in browser]
        B --> C[Upload]
    end

    subgraph Server["⚡ YukPin"]
        D[(Encrypted data only)]
    end

    subgraph Receiver["📥 Receiver"]
        E[Enter PIN] --> F[Download]
        F --> G[Decrypt in browser]
        G --> H[Save files]
    end

    C --> D
    D --> F

    style Server fill:#FFF4E5,stroke:#FF9500
```

### Step by step

| Step | What happens |
|:-:|---|
| **1** | **Pick** one or more files, or write a note. |
| **2** | **Choose** how long to keep it and how many downloads to allow. |
| **3** | **Lock.** Your browser encrypts everything on your device. |
| **4** | **Upload.** Only encrypted data is sent to YukPin. |
| **5** | **Share** the PIN, the link or the QR code. |
| **6** | **Enter the PIN** on the receiving device. |
| **7** | **Unlock.** The receiver's browser decrypts and saves the files. |
| **8** | **Gone.** The share is deleted once the download limit or the time limit is reached. |

<details>
<summary><b>📤 Sending flow</b></summary>
<br>

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Browser
    participant Server as YukPin

    User->>App: Select files
    App->>App: Encrypt files
    App->>Server: Upload encrypted data
    Server-->>App: Share created
    App-->>User: Show PIN, link and QR code
```

</details>

<details>
<summary><b>📥 Receiving flow</b></summary>
<br>

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant App as Browser
    participant Server as YukPin

    User->>App: Enter PIN
    App->>Server: Request share
    Server-->>App: Encrypted data
    App->>App: Decrypt files
    App-->>User: Save files
```

</details>

---

## 🏗️ Architecture

YukPin is built on one principle: **the server never handles readable data.**

| Layer | Responsibility |
|---|---|
| **Browser app** | User interface, plus all encryption and decryption |
| **API** | Creates shares, validates requests and enforces expiry and download limits |
| **Storage** | Holds encrypted data until the share is deleted |

Because encryption happens on the user's device, the server stays lightweight and can't see what's being shared.

---

## 🔒 Security

YukPin is designed so that **we can't see what you share**.

| | |
|---|---|
| 🔐 **Encrypted before upload** | Files never leave your device unencrypted. |
| 🙈 **Zero-knowledge server** | The server never receives your encryption key or your readable files. |
| ✅ **Proven algorithms** | Uses standard, well-reviewed encryption built into modern browsers. |
| 🧩 **Tamper detection** | Changed or damaged data will not decrypt. |
| 🗑️ **Deleted by default** | With the default settings, a share is deleted after one download or 15 minutes. |
| 🛡️ **Abuse protection** | Requests are checked for bots, and repeated wrong PINs are blocked. |

Read more about the design at **[yukpin.kr/how-it-works](https://yukpin.kr/how-it-works)**.

> [!TIP]
> For sensitive content, add a password, keep the download limit at 1, and send the PIN over a private channel.

> [!IMPORTANT]
> **Found a vulnerability?** Please do not open a public issue. Report it privately; see [`SECURITY.md`](SECURITY.md).

---

## ❓ FAQ

<details>
<summary><b>Is YukPin free? Do I need an account?</b></summary>
<br>
Yes, it's free, and no. There's no sign-up and nothing to install.
</details>

<details>
<summary><b>Can YukPin see my files?</b></summary>
<br>
No. Files are encrypted in your browser before upload, and YukPin stores only encrypted data.
</details>

<details>
<summary><b>How long do shares last?</b></summary>
<br>
You choose 5 minutes, 15 minutes, 1 hour, 6 hours or 24 hours. A share is also deleted as soon as it reaches its download limit (1 by default).
</details>

<details>
<summary><b>How big can a file be?</b></summary>
<br>
Up to 100 MB per share. Several files are bundled into one share automatically.
</details>

<details>
<summary><b>Can I use it on a shared or public PC?</b></summary>
<br>
Yes. That's one of the main use cases: get your file onto a printing or library PC without signing in to anything.
</details>

<details>
<summary><b>Is the PIN case-sensitive?</b></summary>
<br>
No. The PIN uses letters and numbers, and upper or lower case both work.
</details>

<details>
<summary><b>What if someone guesses my PIN?</b></summary>
<br>
Repeated wrong guesses are blocked, and shares are short-lived. For sensitive content, add a password and share the PIN privately.
</details>

More answers at **[yukpin.kr/faq](https://yukpin.kr/faq)**.

---

## 📂 About This Repository

This repository contains the **product overview and high-level architecture** of YukPin. The application source code is not included.

```
.
├── README.md
├── SECURITY.md
└── docs/
    ├── index.html          # project page (GitHub Pages)
    ├── yukpin-how-it-works.gif
    ├── the-problem.png
    └── the-solution.png
```

💬 Feedback and ideas are welcome in [Issues](../../issues) and [Discussions](../../discussions).

---

## 📄 License

Documentation and images © YukPin. All rights reserved unless stated otherwise.

<br>

<div align="center">

**⚡ YukPin** — Encrypted in your browser · Deleted after download

[yukpin.kr](https://yukpin.kr) · [Contact](https://yukpin.kr/contact) · [Privacy](https://yukpin.kr/privacy) · [Terms](https://yukpin.kr/terms)

<sub>If you find YukPin useful, consider giving this repo a ⭐</sub>

</div>
