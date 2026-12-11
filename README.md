<div align="center">

# ⚡ YukPin

### Share files, notes and links with just a PIN.

End-to-end encrypted · No account · No app · No cable

<br>

[![Encryption](https://img.shields.io/badge/Encryption-End--to--End-FF9500?style=for-the-badge&logo=letsencrypt&logoColor=white)](#-security)
[![Account](https://img.shields.io/badge/Account-Not_Required-1F2A44?style=for-the-badge)](#-faq)
[![Platform](https://img.shields.io/badge/Platform-Any_Browser-1F2A44?style=for-the-badge&logo=googlechrome&logoColor=white)](#-features)
[![Shares](https://img.shields.io/badge/Shares-Auto--Expire-FF9500?style=for-the-badge)](#-security)

<br>

**[🌐 Website](https://yukpin.kr)** &nbsp;•&nbsp;
**[📖 How it works](#-how-it-works)** &nbsp;•&nbsp;
**[🔒 Security](#-security)** &nbsp;•&nbsp;
**[❓ FAQ](#-faq)**

<br>

<img src="docs/yukpin-how-it-works.gif" alt="Animated overview of how YukPin works" width="860">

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

**YukPin** is the fastest way to move something from one device to another.

1. Upload a file, note or link.
2. Get a short **PIN**.
3. Enter the PIN on any other device to download it.

Everything is **encrypted in your browser before it is uploaded**, and every share **expires automatically**. YukPin stores only locked data it cannot read.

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
| 6 | **No cable? No problem.** | Share across any devices with a browser. |

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

#### 🔒 End-to-end encrypted
Files are locked on your device and unlocked only on the receiver's device.

#### 🔢 PIN-based sharing
No long links, no sign-up. Share one short PIN.

#### 📁 Files, notes and links
Send one file, many files at once, a text note or a URL.

#### 🤖 Messenger bot
Forward a file to the YukPin bot and get a PIN back in the chat.

</td>
<td width="50%" valign="top">

#### ⏳ Auto-expiring
Shares are deleted automatically once they expire.

#### 🔁 Reliable transfers
Large files upload and download reliably, even on unstable connections.

#### 🛡️ Abuse protection
Built-in protection against bots and PIN guessing.

#### 🌐 Works anywhere
Runs in any modern browser on desktop or mobile, with nothing to install.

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
| **2** | **Lock.** Your browser encrypts everything on your device. |
| **3** | **Upload.** Only encrypted data is sent to YukPin. |
| **4** | **Get a PIN** for this share. |
| **5** | **Share the PIN** in person, by message or by call. |
| **6** | **Enter the PIN** on the receiving device. |
| **7** | **Unlock.** The receiver's browser decrypts and saves the files. |
| **8** | **Gone.** The share expires and is deleted automatically. |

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
    App-->>User: Show PIN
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

YukPin is built on a simple principle: **the server never handles readable data.**

| Layer | Responsibility |
|---|---|
| **Browser app** | User interface, plus all encryption and decryption |
| **API** | Creates shares, validates requests and manages expiry |
| **Storage** | Holds encrypted data until the share expires |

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
| ⏳ **Short-lived** | Shares are deleted automatically when they expire. |
| 🛡️ **Abuse protection** | Requests are checked for bots, and repeated wrong PINs are blocked. |

> [!TIP]
> For sensitive content, send the PIN over a private channel and only to the person it's meant for.

> [!IMPORTANT]
> **Found a vulnerability?** Please do not open a public issue. Report it privately; see [`SECURITY.md`](SECURITY.md).

---

## ❓ FAQ

<details>
<summary><b>Do I need an account?</b></summary>
<br>
No. Upload, get a PIN, share it.
</details>

<details>
<summary><b>Can YukPin see my files?</b></summary>
<br>
No. Files are encrypted in your browser before upload, and YukPin stores only encrypted data.
</details>

<details>
<summary><b>How long do shares last?</b></summary>
<br>
Every share expires automatically and is then deleted.
</details>

<details>
<summary><b>Can I use it on a shared or public PC?</b></summary>
<br>
Yes. That's one of the main use cases: get your file onto a printing or library PC without signing in to anything.
</details>

<details>
<summary><b>What if my connection drops?</b></summary>
<br>
Transfers are built to cope with interruptions, so large files don't have to start over.
</details>

<details>
<summary><b>Can I send more than one file?</b></summary>
<br>
Yes. Select several files and the receiver gets all of them with one PIN.
</details>

<details>
<summary><b>What if someone guesses my PIN?</b></summary>
<br>
Repeated wrong guesses are blocked, and shares expire quickly. For sensitive content, share the PIN privately.
</details>

---

## 📂 About This Repository

This repository contains the **product overview and high-level architecture** of YukPin. The application source code is not included.

```
.
├── README.md
├── SECURITY.md
└── docs/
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

**⚡ YukPin** — Share files instantly. No apps. No limits.

<sub>If you find YukPin useful, consider giving this repo a ⭐</sub>

</div>
