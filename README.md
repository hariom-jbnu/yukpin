<div align="center">

# YukPin

**Share files and notes with just a PIN. End-to-end encrypted.**

No accounts. No links to copy. No cables. Just send the PIN.

[Website](https://yukpin.kr) · [Why YukPin](#why-yukpin) · [How it works](#how-it-works) · [Security](#security) · [FAQ](#faq)

</div>

---

<!-- ![How YukPin works](docs/yukpin-how-it-works.gif) -->

---

## What is YukPin?

YukPin is a simple way to move files, notes and links from one device to another. Upload something and you get a short PIN. Anyone who enters that PIN on YukPin can download it until the share expires.

Everything is encrypted **in your browser** before it is uploaded. YukPin stores only locked data it cannot read.

---

## Why YukPin?

### The problem

Sending one file to one person, or to your own laptop, is still harder than it should be.

<!-- ![Everyday file-sharing problems](docs/the-problem.png) -->

| | Problem | What happens today |
|---|---|---|
| 1 | **Too many steps** | Find the contact, pick the app, attach, send, then open it on the other side. |
| 2 | **Who can access your file?** | One wrong tap and the file goes to the wrong person. |
| 3 | **Files left behind** | Shared files stay in the cloud long after anyone needs them. |
| 4 | **Links can leak** | "Anyone with the link" means anyone who finds it, too. |
| 5 | **Another login** | Signing in to email or cloud storage on a shared PC just to get one PDF. |
| 6 | **No cable** | Moving something from phone to laptop shouldn't need a cable. |

### The solution

**Same needs. A simpler way.**

<!-- ![How YukPin solves it](docs/the-solution.png) -->

| | Use case | With YukPin |
|---|---|---|
| 1 | **One tap. Done.** | Forward a document to the YukPin bot and get a PIN instantly. |
| 2 | **Share instantly** | Share Wi-Fi details or meeting links with a PIN. |
| 3 | **Copy here, use there** | Move notes, snippets and URLs between your phone and desktop. |
| 4 | **Print without the hassle** | Send a file to a printing PC without signing in to email. |
| 5 | **No extra login** | Get your file without creating another account. |
| 6 | **No cable? No problem.** | Share across any devices with a browser. |

---

## Features

| | |
|---|---|
| 🔒 **End-to-end encrypted** | Files are locked on your device and unlocked only on the receiver's device. |
| 🔢 **PIN-based sharing** | No long links or sign-up. Share one short PIN. |
| 📁 **Files, notes and links** | Send a single file, several files at once, a text note or a URL. |
| 🤖 **Messenger bot** | Forward a file to the YukPin bot and get a PIN back in the chat. |
| ⏳ **Auto-expiring** | Shares are deleted automatically after they expire. |
| 🔁 **Reliable transfers** | Large files upload and download reliably, even on unstable connections. |
| 🛡️ **Abuse protection** | Built-in protection against bots and PIN guessing. |
| 🌐 **Works in the browser** | Nothing to install, on desktop or mobile. |

---

## How It Works

### At a glance

```mermaid
flowchart LR
    subgraph Sender["Sender"]
        A[Select files] --> B[Encrypt in browser]
        B --> C[Upload]
    end

    subgraph Server["YukPin"]
        D[(Encrypted data only)]
    end

    subgraph Receiver["Receiver"]
        E[Enter PIN] --> F[Download]
        F --> G[Decrypt in browser]
        G --> H[Save files]
    end

    C --> D
    D --> F
```

### Step by step

1. **Pick your files.** Choose one or more files, or write a note.
2. **Locked on your device.** Your browser encrypts everything before it leaves your device.
3. **Upload.** Only the encrypted data is sent to YukPin.
4. **Get a PIN.** YukPin shows you a PIN for this share.
5. **Share the PIN.** Send it to the receiver however you like: in person, by message or by call.
6. **Enter the PIN.** The receiver opens YukPin and enters the PIN.
7. **Unlocked on their device.** The receiver's browser decrypts the files and saves them.
8. **Gone.** The share expires and is deleted automatically.

### Sending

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

### Receiving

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

---

## Architecture

YukPin is made of three parts:

| Part | What it does |
|---|---|
| **Browser app** | The interface, plus all encryption and decryption |
| **API** | Creates shares, checks requests and handles expiry |
| **Storage** | Holds encrypted data until the share expires |

The heavy work (encryption and decryption) happens on the user's device, so the server stays simple and never handles readable data.

---

## Security

YukPin is designed so that **we can't see what you share**.

- **Encrypted before upload.** Files never leave your device unencrypted.
- **Zero-knowledge server.** The server never receives your encryption key or your readable files.
- **Proven algorithms.** Encryption uses standard, well-reviewed algorithms built into modern browsers.
- **Tamper detection.** Encrypted data that has been changed or damaged will not decrypt.
- **Short-lived by design.** Shares are deleted automatically when they expire.
- **Abuse protection.** Requests are checked for bots, and repeated wrong PINs are blocked.

### Your part

- Share the PIN only with the person it's meant for.
- Use a private channel to send the PIN when the content is sensitive.

### Reporting a vulnerability

Please **do not** open a public issue for security problems. Report them privately; see [`SECURITY.md`](SECURITY.md).

---

## FAQ

**Do I need an account?**
No. Upload, get a PIN, share it.

**Can YukPin see my files?**
No. Files are encrypted in your browser before upload, and YukPin stores only encrypted data.

**How long do shares last?**
Every share expires automatically and is then deleted.

**Can I use it on a shared or public PC?**
Yes. That's one of the main use cases: get your file onto a printing or library PC without signing in to anything.

**What happens if my connection drops?**
Transfers are built to cope with interruptions, so large files don't have to start over.

**Can I send more than one file?**
Yes. Select several files and the receiver gets all of them with one PIN.

**What if someone guesses my PIN?**
Repeated wrong guesses are blocked, and shares expire quickly. For sensitive content, share the PIN privately.

---

## About This Repository

This repository documents the **design and architecture** of YukPin. The application source code is not included.

Feedback, ideas and discussion are welcome in [Issues](../../issues) and [Discussions](../../discussions).

---

## License

Documentation and images © YukPin. All rights reserved unless stated otherwise.

<div align="center">

**YukPin** · Share files instantly. No apps. No limits.

</div>
