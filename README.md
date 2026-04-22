# Data Communication and Computer Networking (DCCN) Lab Projects

This repository contains various networking projects and lab assignments, ranging from PCAP analysis to socket programming (TCP/UDP, FTP-like systems, and encrypted chat).

---

## 🛠 Prerequisites

Ensure you have the following installed on your system:
- **GCC / G++**: For compiling C and C++ programs.
- **Python 3**: For running the PCAP analysis scripts.
- **Python Libraries**: `scapy`, `matplotlib` (required for Assignment 1).
  ```bash
  pip install scapy matplotlib
  ```

---

## 📂 Project Structure and Usage

### 1. Assignment 1: PCAP Analyzer
**Location**: `122cs0026_assig1/122cs0026_assig1/`

Analyze packet capture files to extract statistics about protocols, hosts, and flows.
- **Run**:
  ```bash
  cd 122cs0026_assig1/122cs0026_assig1/
  python3 pcap_an.py
  ```
- **Input**: Enter the filename (e.g., `122cs0026.pcap`), target IP, and port when prompted.

---

### 2. Lab 3: Concurrent Socket Operations
**Location**: `122cs0026_DCCN_lab3/122cs0026_DCCN_lab3/`

A server that handles multiple requests for number analysis (even/odd), palindrome checking, and finding the longest string.
- **Compile & Run Server**:
  ```bash
  gcc server.c -o server
  ./server
  ```
- **Compile & Run Client**:
  ```bash
  gcc client.c -o client
  ./client
  ```
- **Note**: The client code has a hardcoded IP (`172.16.25.64`). For local testing, you may need to change line 91 in `client.c` to `127.0.0.1` and recompile.
- **Interactive Menu**: The client provides a menu for:
  1. Count even/odd numbers.
  2. Count palindromes.
  3. Find the longest string.

---

### 3. Assignment 3: FTP-like Client/Server
**Location**: `122cs0026_dccn_assg3/`

Implementation of an FTP-style file management system over TCP and UDP.
- **Compile TCP**:
  ```bash
  g++ tcp_server.cpp -o tcp_server
  g++ tcp_client.cpp -o tcp_client
  ```
- **Run TCP**:
  ```bash
  ./tcp_server
  ./tcp_client <server_ip>
  ```
- **Commands**: `MKD`, `CWD`, `PWD`, `LIST`, `STOR <file>`, `RETR <file>`, `QUIT`.

---

### 4. Assignment 4: Encrypted Chat Server
**Location**: `122cs0026_assignment4/`

A multi-client chat server that uses a simple encryption key to broadcast messages securely.
- **Compile**:
  ```bash
  gcc server.c -o server -lpthread
  gcc client.c -o client -lpthread
  ```
- **Run**:
  ```bash
  ./server
  ./client
  ```
- **Note**: The server listens on port `8080` (despite the terminal message saying `5000`). The client is configured to connect to `127.0.0.1:8080`.
- **Usage**: Type your message in the client terminal. It will be encrypted by the server and broadcast to other clients.


---

### 5. DCCN Extra Patterns (dccn_e)
**Location**: `dccn_e/dccn_e/`

Includes advanced networking patterns like `poll()`, `select()`, and Peer-to-Peer (P2P) communication.
- **Examples**:
  - **P2P**: `gcc p2p.c -o p2p`
  - **Select**: `g++ select_s.cpp -o select_s` and `g++ select_c.cpp -o select_c`
  - **Poll**: `g++ poll_s.cpp -o poll_s` and `g++ poll_c.cpp -o poll_c`

---

## 📝 General Compilation Note
For all C/C++ files, the general syntax is:
- **C**: `gcc <filename>.c -o <output_name>`
- **C++**: `g++ <filename>.cpp -o <output_name>`
- If the program uses threads (like in Assignment 4), append `-lpthread`.
