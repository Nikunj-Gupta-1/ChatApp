# ChatApp

A secure, multi-flavor Peer-to-Peer (P2P) Encrypted Chat application suite. This project includes three distinct client implementations (Desktop GUI, Web/Browser UI, and Command-Line Interface) designed to demonstrate secure, modern network communications.

The application features authenticated key exchanges, forward-secret encryption, integrity verification, replay-attack prevention, and traffic-analysis mitigations.

---

## Repository Structure

The folder structure is organized by implementation type to keep the codebase clean and modular:

```
ChatApp/
├── requirements.txt            # Project dependencies
├── README.md                   # Project documentation & learning logs
├── p2p/                        # Python virtual environment (venv)
├── build/                      # PyInstaller build cache directory
├── dist/                       # PyInstaller output directory for compiled binaries
│
├── desktop/                    # Desktop GUI Applications
│   ├── chat_app_gui.py         # Tkinter-based desktop chat application (GUI)
│   ├── chat_app_gui.spec       # PyInstaller specification file for compiling the GUI
│   └── voice_chat_experimental.py # Prototype extending GUI with voice negotiation stubs
│
├── web/                        # Flask Web Application
│   ├── app.py                  # Flask backend with Socket.IO integration
│   └── templates/
│       └── index.html          # Responsive CSS/HTML5 browser chat interface
│
└── cli/                        # Terminal Application
    └── chat_app_cli.py         # Command-line based terminal P2P client
```

---

## Features & Implementations

### 1. Desktop GUI Client (`desktop/chat_app_gui.py`)
*   **Tkinter User Interface**: A clean desktop panel showing logs, a real-time list of connected peers, broadcast options, and message composition.
*   **Server/Client Toggle**: Easily toggle between spinning up a local listener or connecting to a remote IP address.
*   **Targeted Send & Broadcast**: In Server Mode, you can choose to send messages to a specific peer or broadcast to all connected clients.
*   **PyInstaller Specification**: Bundled with a configuration file (`chat_app_gui.spec`) to build standalone `.exe` or `.app` executables.

### 2. Browser/Web Client (`web/`)
*   **Flask & Socket.IO**: A web server implementation hosting WebSockets.
*   **Modern CSS Dark Theme**: Responsive styling featuring dark-mode palettes, state transitions, pulse connection indicators, and scrollable chat feeds.
*   **Cross-Origin Ready**: CORS-configured to allow clients from different devices on the local area network (LAN) to connect using the server's local IP.

### 3. CLI Terminal Client (`cli/chat_app_cli.py`)
*   **Resource-Light Console Client**: A pure command-line equivalent that executes the identical cryptographic protocols without GUI overhead.

### 4. Experimental Voice Stub (`desktop/voice_chat_experimental.py`)
*   **Negotiation Protocol**: Lays the foundation for audio streaming by implementing in-channel control signaling (`__VOICE_REQUEST__`, `__VOICE_ACCEPT__`, `__VOICE_DECLINE__`, and `__VOICE_STOP__`).
*   **Connection Handover**: Automatically suspends the text connection, launches a stub socket on the port in voice mode, and safely handles connection reversion upon termination.

---

## Cryptography & Security Architecture

The suite implements a robust, multi-layered security protocol designed to protect user communications:

```mermaid
sequenceDiagram
    autonumber
    Participant Client
    Participant Server

    Note over Client,Server: Phase 1: Authentication & Identity Exchange
    Client->>Server: Connect (TCP)
    Client->>Server: Send Username + RSA Public Key (Client Identity)
    Server->>Client: Send Username + RSA Public Key (Server Identity)

    Note over Client,Server: Phase 2: Signed Ephemeral Diffie-Hellman Handshake
    Client->>Client: Generate Ephemeral DH Keypair (X_c, Y_c)
    Client->>Client: Sign DH Public Key (Y_c) using Client RSA Private Key
    Client->>Server: Send Y_c + Signature
    Server->>Server: Verify Signature using Client's RSA Public Key
    Server->>Server: Generate Ephemeral DH Keypair (X_s, Y_s)
    Server->>Server: Sign DH Public Key (Y_s) using Server RSA Private Key
    Server->>Client: Send Y_s + Signature
    Client->>Client: Verify Signature using Server's RSA Public Key
    
    Note over Client,Server: Phase 3: Symmetric Key Derivation
    Client->>Client: Compute Shared Secret (K = Y_s ^ X_c mod p)
    Client->>Client: Derive AES (enc_key) & HMAC (mac_key) via KDF
    Server->>Server: Compute Shared Secret (K = Y_c ^ X_s mod p)
    Server->>Server: Derive AES (enc_key) & HMAC (mac_key) via KDF

    Note over Client,Server: Phase 4: Encrypted Communication (Encrypt-then-MAC)
    Client->>Client: Encrypt (AES-256-CBC) + Compute HMAC-SHA256
    Client->>Server: Send Frame: Counter + IV + Ciphertext + HMAC
    Server->>Server: Verify HMAC, Check Counter, Decrypt AES
```

### Protocol Details:
1.  **Identity Verification**: Long-term RSA-2048 keypairs (saved locally to `my_key.pem`) serve as cryptographic identities.
2.  **Signed Ephemeral Diffie-Hellman**: Ephemeral Diffie-Hellman (DH) keys are exchanged and signed by each node's RSA key. This verifies the exchange and ensures **Perfect Forward Secrecy (PFS)**—if long-term keys are compromised in the future, past session keys cannot be decrypted.
3.  **Key Derivation Function (KDF)**: A SHA-256 based KDF hashes the DH shared secret with distinct context strings to derive separate symmetric encryption keys (`enc_key`) and integrity keys (`mac_key`).
4.  **Encrypt-then-MAC (AES-256-CBC + HMAC-SHA256)**: 
    *   Confidentiality: Messages are encrypted with AES-256 in CBC mode.
    *   Integrity: A Hash-based Message Authentication Code (HMAC) is computed over the sequence counter, IV, and ciphertext. This blocks active tampering or chosen-ciphertext attacks.
5.  **Anti-Replay Counter**: Senders increment a 64-bit sequence counter with each packet. The receiver verifies that incoming counters are strictly greater than the last received counter, preventing replay attacks.
6.  **Adaptive Traffic Padding**: When active, threads transmit randomized dummy records (`is_dummy: True`) at constant intervals. A network listener cannot infer message frequency or size based on packet patterns.
7.  **Password Gate & Lockout**: A 3-strike password authentication gate safeguards the chat. If a client inputs 3 incorrect passwords, the client application shuts down, and a log alert of a potential attack and its source IP is sent to the server.

---

## What I Learned (Key Takeaways)

Working on this application provided deep insights into network programming, system design, applied cryptography, and software packaging:

### 1. Socket Programming & Framing
*   **TCP Stream Semantics**: TCP is a stream-oriented protocol, not packet-oriented. Data sent via separate calls can arrive concatenated or fragmented. I learned to implement **length-prefixed framing** (prepending a 4-byte big-endian integer payload length) to ensure clean packet boundaries.
*   **Concurrency**: Managing peer inputs and UI updates simultaneously requires multithreading. I learned to use worker threads with thread-safe queues to avoid UI freezing.

### 2. Defensive Cryptographic Design
*   **Encryption is Not Integrity**: Encrypted text can still be modified in transit (e.g., bit-flipping attacks). I learned that combining encryption with an HMAC in an **Encrypt-then-MAC** pattern is critical for secure data transport.
*   **Mitigating Traffic Analysis**: Even encrypted traffic leaks data via metadata (timing, packet sizing). I learned how to mask these patterns by running background loops that inject dummy packets to maintain a constant data rate.

### 3. Web Sockets vs. Raw TCP Sockets
*   I learned how to bridge browser environments (using Socket.IO and WebSockets) with desktop environments (using standard BSD/TCP sockets) and how to handle connection events and session scopes across different client models.

### 4. Cross-Platform Compilation
*   I learned how to package Python modules, dependencies (like PyCryptodome), and static assets into standalone binary executables using PyInstaller configuration files.

---

## Installation & Setup

### Prerequisites
*   Python 3.8 or higher.
*   `pip` package manager.

### Install Dependencies
Install the required packages globally or within your virtual environment:
```bash
pip install -r requirements.txt
```

---

## Running the Applications

### 1. Desktop GUI App
Navigate to the `desktop` directory and run:
```bash
python desktop/chat_app_gui.py
```
*   **To run as Server**: Leave "Server host" blank, enter a port (default: 9999), set a password, and click **Start**.
*   **To run as Client**: Enter the Server's IP address, the port, the server's password, and click **Start**.

### 2. Web App
Navigate to the `web` directory and run the Flask server:
```bash
python web/app.py
```
1.  Open your browser and navigate to `http://localhost:5050` (or `http://<server-ip>:5050` from other devices on the same network).
2.  Follow the prompts to launch as a Server or connect as a Client.

### 3. CLI Terminal App
Navigate to the `cli` directory and run:
```bash
python cli/chat_app_cli.py
```
Follow the interactive command-line prompts to establish your connection.
