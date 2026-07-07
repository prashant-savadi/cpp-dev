# Chapter 44 — Networking Basics (TCP, UDP, HTTP/HTTPS, Sockets, DNS, TLS, REST)

> **Frequency:** ⭐⭐⭐ (Frequently Asked; ⭐⭐⭐⭐ for backend/infra roles) | **Difficulty:** Medium | **Expected interview time:** 20–30 min | **Importance:** 8/10
>
> **Section:** S11 Networking Basics | **Week:** 6 | **Prerequisites:** Ch 38 (threads — servers are concurrent), basic I/O. Builds toward system design (Week 8).

---

## Table of Contents
1. [Learning Objectives](#1-learning-objectives)
2. [Prerequisites](#2-prerequisites)
3. [Intuition & Real-World Analogy](#3-intuition--real-world-analogy)
4. [Complete Explanation (Theory)](#4-complete-explanation-theory)
   - 4.1 The Layered Model (TCP/IP)
   - 4.2 IP Addresses and Ports
   - 4.3 UDP
   - 4.4 TCP
   - 4.5 Sockets API
   - 4.6 DNS
   - 4.7 HTTP and HTTPS
   - 4.8 TLS Overview
   - 4.9 REST Basics
   - 4.10 Common Server Architectures
5. [Visual Explanation (ASCII Diagrams)](#5-visual-explanation-ascii-diagrams)
6. [Syntax Reference](#6-syntax-reference)
7. [Worked Examples](#7-worked-examples-copyable-compilable)
8. [Step-by-Step Walkthrough](#8-step-by-step-walkthrough)
9. [Legacy C++ vs Modern C++](#9-legacy-c-vs-modern-c)
10. [Cross-Language Comparison](#10-cross-language-comparison)
11. [Compiler Behavior & Memory Implications](#11-compiler-behavior--memory-implications)
12. [Performance Considerations](#12-performance-considerations)
13. [Common Mistakes](#13-common-mistakes)
14. [Best Practices & Coding Standards](#14-best-practices--coding-standards)
15. [Interview Expectations & Real Industry Usage](#15-interview-expectations--real-industry-usage)
16. [FAQs](#16-faqs)
17. [Exercises](#17-exercises)
18. [Memory Tricks](#18-memory-tricks)
19. [Summary + Pointer-Based Recap](#19-summary--pointer-based-recap)
20. [Revision Notes + Cheat Sheet](#20-revision-notes--cheat-sheet)

---

## 1. Learning Objectives

By the end of this chapter you will be able to:

- Explain the **TCP/IP stack** and where TCP, UDP, IP, HTTP, and TLS sit.
- Compare **TCP** (reliable, connection-oriented) vs **UDP** (datagram, best-effort).
- Draw the **TCP three-way handshake** and teardown.
- Use the **Berkeley sockets API** from C++ for a minimal client/server.
- Describe **DNS** resolution (A/AAAA, caching, TTL).
- Summarize **HTTP/1.1** request/response structure and **HTTPS** = HTTP + TLS.
- Explain **TLS** handshake purpose (confidentiality, integrity, authentication).
- State **REST** constraints and map them to HTTP verbs/status codes.
- Recognize production patterns: thread-per-connection, thread pool, event loop (overview).

---

## 2. Prerequisites

- **Threads (Ch 38):** servers handle many clients concurrently.
- **Blocking vs non-blocking I/O** — introduced here; deep async in production uses epoll/IOCP.
- Basic command line: `curl`, `ping` (helpful).

Compile socket examples on Linux/macOS/MinGW with:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file && ./file
```

> **Windows note:** Native MSVC uses Winsock (`WSAStartup`, different headers). This chapter uses **POSIX sockets** (`<sys/socket.h>`) as in the book's g++ convention. On pure MSVC, translate `close` → `closesocket`, link `ws2_32`.

---

## 3. Intuition & Real-World Analogy

### The problem this solves

Programs on different machines must exchange bytes reliably (or quickly) over unpredictable networks. The OS and protocols hide packet loss, reordering, and addressing so your C++ code can `send()` a buffer and (with TCP) trust delivery order.

### Analogy: postal system

- **IP address** = street address of a building.
- **Port** = apartment number — many services in one host.
- **UDP** = postcard — small, fire-and-forget, may be lost, no guaranteed order.
- **TCP** = registered mail with tracking — connection set up (handshake), numbered parcels, retransmit on loss, in-order delivery.
- **HTTP** = the **form letter format** inside the envelope (method, path, headers, body).
- **TLS** = a **locked tamper-evident envelope** plus ID check (certificates).
- **DNS** = phone book — `example.com` → IP address.

---

## 4. Complete Explanation (Theory)

### 4.1 The Layered Model (TCP/IP)

```text
  Application   HTTP, DNS queries, your protocol
  Transport     TCP, UDP (ports, reliability)
  Internet      IP (routing, addresses)
  Link          Ethernet, Wi-Fi (frames)
```

**Encapsulation:** HTTP bytes → TCP segments → IP packets → link frames.

Interviewers want you to **place problems at the right layer**: "timeout" might be TCP, HTTP, or app-level.

### 4.2 IP Addresses and Ports

- **IPv4:** 32-bit, dotted decimal `203.0.113.10`. **IPv6:** 128-bit hex.
- **Port:** 16-bit multiplexor on a host. Well-known: 80 HTTP, 443 HTTPS, 53 DNS.
- **Socket** = `(protocol, local IP, local port, remote IP, remote port)` tuple during TCP connection.

**Client ephemeral port:** OS picks high port (e.g., 49152+) for outbound connections.

### 4.3 UDP

**User Datagram Protocol:** connectionless. `sendto`/`recvfrom`. No guarantee of delivery, order, or duplicate-free stream. Low overhead — used for DNS, VoIP, gaming, QUIC (over UDP).

**Use when:** loss tolerable, latency critical, or app implements its own reliability.

### 4.4 TCP

**Transmission Control Protocol:** connection-oriented, **reliable byte stream**, ordered delivery, congestion control.

**Three-way handshake (connection establishment):**

1. Client → Server: **SYN** (seq = x)
2. Server → Client: **SYN-ACK** (seq = y, ack = x+1)
3. Client → Server: **ACK** (ack = y+1)

Connection **ESTABLISHED**. Data transfer with sliding window, ACKs, retransmissions.

**Teardown:** FIN/ACK exchange (four-way possible).

**Head-of-line blocking:** TCP delivers in order — one lost segment delays later data.

### 4.5 Sockets API

Berkeley/POSIX flow:

**Server:** `socket` → `bind` → `listen` → `accept` → `read`/`write` → `close`
**Client:** `socket` → `connect` → `write`/`read` → `close`

`getaddrinfo` — modern address resolution (IPv4/IPv6, replaces `gethostbyname`).

Blocking calls wait until data/connection; non-blocking + `select`/`poll`/`epoll` for scalable servers.

### 4.6 DNS

**Domain Name System:** hierarchical distributed database.

Query flow (simplified):
1. Stub resolver → recursive resolver (ISP/8.8.8.8).
2. Root → TLD (.com) → authoritative nameserver.
3. Answer: **A** (IPv4), **AAAA** (IPv6), **CNAME** alias, **MX** mail.

**Caching & TTL:** answers cached for `TTL` seconds — affects failover speed.

`getaddrinfo("example.com", "443", ...)` triggers DNS in the client.

### 4.7 HTTP and HTTPS

**HTTP/1.1** text protocol (HTTP/2 binary multiplexed; HTTP/3 over QUIC/UDP — awareness).

Request line: `GET /path HTTP/1.1`
Headers: `Host:`, `Content-Length:`, `Connection: keep-alive`
Blank line, optional body.

Response: `HTTP/1.1 200 OK` + headers + body.

**Verbs:** GET (read), POST (create/submit), PUT (replace), PATCH (partial), DELETE.
**Idempotency:** GET/PUT/DELETE idempotent; POST usually not.

**HTTPS:** HTTP over **TLS** on port 443. Not a separate protocol — same verbs, encrypted transport.

### 4.8 TLS Overview

**Transport Layer Security** (successor to SSL):

Goals: **confidentiality** (encryption), **integrity** (MAC/AEAD), **authentication** (certificates).

Simplified handshake (TLS 1.2 style):
1. ClientHello (ciphers, random)
2. ServerHello + certificate + ServerHelloDone
3. Client verifies cert chain (PKI), key exchange
4. Finished messages — encrypted application data follows

**TLS 1.3:** fewer round trips, modern ciphers only.

C++ apps typically use **OpenSSL**, **BoringSSL**, **mbedTLS**, or a library (Boost.Beast, curl) — rarely hand-roll TLS.

### 4.9 REST Basics

**Representational State Transfer** — architectural **style**, not a protocol.

Constraints (Fielding): client-server, stateless, cacheable, uniform interface (resources identified by URIs, representations in JSON/XML), layered system.

**Mapping:**
- Resource `/users/42` — GET read, PUT update, DELETE remove.
- Status: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Server Error.

**Not REST:** RPC-style POST everything to `/doAction` with opaque body (common but not REST-pure).

### 4.10 Common Server Architectures

| Model | Pros | Cons |
|-------|------|------|
| **Thread per connection** | Simple | Doesn't scale to 10k connections |
| **Thread pool + blocking accept** | Moderate | Blocks on slow clients |
| **Event loop (epoll/kqueue/IOCP)** | High concurrency | Complex code |
| **Reverse proxy (nginx)** | TLS termination, load balance | Extra hop |

C++ microservices often: **Boost.Beast** / **gRPC** / **custom TCP** + thread pool (Ch 42 queue).

---

## 5. Visual Explanation (ASCII Diagrams)

### 5.1 TCP three-way handshake

```text
  Client                              Server
    │                                    │
    │──────────── SYN seq=x ────────────►│
    │                                    │
    │◄──────── SYN-ACK seq=y, ack=x+1 ───│
    │                                    │
    │──────────── ACK ack=y+1 ───────────►│
    │                                    │
    │         ESTABLISHED (both sides)   │
    │◄────────── data ──────────────────►│
```

### 5.2 HTTP request/response over TCP

```text
  Client                                         Server
    │  TCP connect :443                             │
    │  TLS handshake                                │
    │  GET /api/v1/users HTTP/1.1                 │
    │  Host: api.example.com                       │
    │  Accept: application/json                    │
    │  ─────────────────────────────────────────►  │
    │                                              │
    │  HTTP/1.1 200 OK                             │
    │  Content-Type: application/json              │
    │  Content-Length: 27                          │
    │  {"id":42,"name":"Ada"}                      │
    │  ◄─────────────────────────────────────────  │
```

### 5.3 DNS resolution path

```text
  app → stub resolver → recursive (8.8.8.8)
                              │
                    cache hit?├──yes──► A record
                              │
                              no
                              ▼
                         root (.)
                              ▼
                         TLD (.com)
                              ▼
                    authoritative NS
                              ▼
                      93.184.216.34
```

### 5.4 Socket server state machine

```text
  [socket] → bind → listen → accept ──► per-client fd
                │                         │
                └─ listening fd           └─ read/write loop
```

### 5.5 Layered encapsulation

```text
  ┌─────────────────────────────────────┐
  │ HTTP body: {"temp":72}              │
  ├─────────────────────────────────────┤
  │ TCP segment (port 443, seq, ack)    │
  ├─────────────────────────────────────┤
  │ IP packet (src/dst IP)              │
  ├─────────────────────────────────────┤
  │ Ethernet frame                      │
  └─────────────────────────────────────┘
```

---

## 6. Syntax Reference

```cpp
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>
#include <unistd.h>

int fd = socket(AF_INET, SOCK_STREAM, 0);  // TCP
int udp = socket(AF_INET, SOCK_DGRAM, 0);    // UDP

sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = INADDR_ANY;

bind(fd, (sockaddr*)&addr, sizeof(addr));
listen(fd, SOMAXCONN);
int client = accept(fd, nullptr, nullptr);

// Client
connect(fd, (sockaddr*)&server, sizeof(server));
send(fd, buf, len, 0);
recv(fd, buf, sizeof(buf), 0);
close(fd);

// Modern resolution
addrinfo hints{}, *res = nullptr;
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
getaddrinfo("localhost", "8080", &hints, &res);
```

---

## 7. Worked Examples (Copyable, Compilable)

### Example 1 — Minimal TCP echo server (single client)

```cpp
// ex1_echo_server.cpp
#include <arpa/inet.h>
#include <cstring>
#include <iostream>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>

int main() {
    int srv = socket(AF_INET, SOCK_STREAM, 0);
    if (srv < 0) { perror("socket"); return 1; }

    int opt = 1;
    setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = INADDR_ANY;
    addr.sin_port = htons(19090);

    if (bind(srv, reinterpret_cast<sockaddr*>(&addr), sizeof(addr)) < 0) {
        perror("bind"); return 1;
    }
    if (listen(srv, 1) < 0) { perror("listen"); return 1; }

    std::cout << "listening 19090\n";
    int cli = accept(srv, nullptr, nullptr);
    if (cli < 0) { perror("accept"); return 1; }

    char buf[256];
    ssize_t n = recv(cli, buf, sizeof(buf) - 1, 0);
    if (n > 0) {
        buf[n] = '\0';
        std::cout << "recv: " << buf;
        send(cli, buf, n, 0);
    }
    close(cli);
    close(srv);
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex1_echo_server.cpp -o srv && ./srv &
sleep 0.2
echo -n "hello" | g++ -x c++ - -o cli -std=c++20 <<'EOF'
#include <arpa/inet.h>
#include <cstring>
#include <iostream>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>
int main(){
    int fd=socket(AF_INET,SOCK_STREAM,0);
    sockaddr_in a{}; a.sin_family=AF_INET; a.sin_port=htons(19090);
    inet_pton(AF_INET,"127.0.0.1",&a.sin_addr);
    connect(fd,(sockaddr*)&a,sizeof(a));
    const char* msg="hello";
    send(fd,msg,5,0);
    char buf[16]; recv(fd,buf,sizeof(buf),0);
    std::cout.write(buf,5); std::cout<<'\n';
    close(fd);
}
EOF
./cli
```

Expected server/client output:

```text
listening 19090
recv: hello
hello
```

### Example 2 — TCP client with `getaddrinfo`

```cpp
// ex2_getaddrinfo_client.cpp
#include <arpa/inet.h>
#include <cstring>
#include <iostream>
#include <netdb.h>
#include <sys/socket.h>
#include <unistd.h>

int main() {
    addrinfo hints{};
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    addrinfo* res = nullptr;
    if (getaddrinfo("127.0.0.1", "19090", &hints, &res) != 0) {
        std::cerr << "getaddrinfo failed\n";
        return 1;
    }

    int fd = -1;
    for (addrinfo* p = res; p; p = p->ai_next) {
        fd = socket(p->ai_family, p->ai_socktype, p->ai_protocol);
        if (fd < 0) continue;
        if (connect(fd, p->ai_addr, p->ai_addrlen) == 0) break;
        close(fd);
        fd = -1;
    }
    freeaddrinfo(res);
    if (fd < 0) { std::cerr << "connect failed (start server first)\n"; return 1; }

    const char* msg = "ping";
    send(fd, msg, 4, 0);
    char buf[16]{};
    recv(fd, buf, sizeof(buf), 0);
    std::cout << "echo=" << buf << '\n';
    close(fd);
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex2_getaddrinfo_client.cpp -o cli2 && ./cli2
```

Expected (with server running):

```text
echo=ping
```

### Example 3 — Manual HTTP/1.1 GET over TCP

```cpp
// ex3_http_get.cpp
#include <iostream>
#include <netdb.h>
#include <sstream>
#include <string>
#include <sys/socket.h>
#include <unistd.h>

int main() {
    const char* host = "example.com";
    const char* port = "80";

    addrinfo hints{}, *res = nullptr;
    hints.ai_socktype = SOCK_STREAM;
    if (getaddrinfo(host, port, &hints, &res) != 0) return 1;

    int fd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
    if (connect(fd, res->ai_addr, res->ai_addrlen) != 0) { freeaddrinfo(res); return 1; }
    freeaddrinfo(res);

    std::ostringstream req;
    req << "GET / HTTP/1.1\r\nHost: " << host << "\r\nConnection: close\r\n\r\n";
    std::string s = req.str();
    send(fd, s.data(), s.size(), 0);

    char buf[4096];
    ssize_t n = recv(fd, buf, sizeof(buf) - 1, 0);
    if (n > 0) {
        buf[n] = '\0';
        std::string resp(buf);
        auto pos = resp.find("\r\n");
        std::cout << (pos == std::string::npos ? resp : resp.substr(0, pos)) << '\n';
    }
    close(fd);
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex3_http_get.cpp -o http && ./http
```

Expected (first line varies slightly):

```text
HTTP/1.1 200 OK
```

### Example 4 — UDP datagram send/receive

```cpp
// ex4_udp.cpp
#include <arpa/inet.h>
#include <cstring>
#include <iostream>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>

int main() {
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    sockaddr_in local{};
    local.sin_family = AF_INET;
    local.sin_addr.s_addr = INADDR_ANY;
    local.sin_port = htons(19091);
    bind(fd, reinterpret_cast<sockaddr*>(&local), sizeof(local));

    sockaddr_in peer{};
    peer.sin_family = AF_INET;
    peer.sin_port = htons(19091);
    inet_pton(AF_INET, "127.0.0.1", &peer.sin_addr);

    const char* msg = "udp";
    sendto(fd, msg, 3, 0, reinterpret_cast<sockaddr*>(&peer), sizeof(peer));

    char buf[16];
    sockaddr_in from{};
    socklen_t fromlen = sizeof(from);
    ssize_t n = recvfrom(fd, buf, sizeof(buf), 0, reinterpret_cast<sockaddr*>(&from), &fromlen);
    std::cout << "got " << std::string(buf, n) << '\n';
    close(fd);
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex4_udp.cpp -o udp && ./udp
```

Expected:

```text
got udp
```

### Example 5 — REST resource map (documentation-only compile)

```cpp
// ex5_rest_map.cpp
#include <iostream>
#include <string_view>

// Illustrates REST mapping — not a real server
enum class Verb { Get, Post, Put, Patch, Delete };

void route(Verb v, std::string_view path) {
    std::cout << "route ";
    switch (v) {
        case Verb::Get:    std::cout << "GET"; break;
        case Verb::Post:   std::cout << "POST"; break;
        case Verb::Put:    std::cout << "PUT"; break;
        case Verb::Patch:  std::cout << "PATCH"; break;
        case Verb::Delete: std::cout << "DELETE"; break;
    }
    std::cout << ' ' << path << '\n';
}

int main() {
    route(Verb::Get,    "/users/42");      // read
    route(Verb::Post,   "/users");         // create
    route(Verb::Put,    "/users/42");      // replace
    route(Verb::Delete, "/users/42");      // remove
}
```

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic ex5_rest_map.cpp -o rest && ./rest
```

Expected:

```text
route GET /users/42
route POST /users
route PUT /users/42
route DELETE /users/42
```

---

## 8. Step-by-Step Walkthrough

**TCP connect from Example 2:**

1. `getaddrinfo("127.0.0.1", "19090", ...)` fills `addrinfo` linked list (IPv4 TCP endpoint).
2. `socket()` creates a **kernel file descriptor** for an endpoint not yet connected.
3. `connect()` sends **SYN** to server:19090; blocks until handshake completes or error.
4. Kernel state → **ESTABLISHED**; `send()` copies bytes to socket send buffer; TCP segments them, ACKed by peer.
5. Server `recv()` returns application bytes; server `send()` echoes.
6. Client `recv()` reads echo; `close()` sends **FIN** (graceful shutdown starts).

**DNS note:** using `"127.0.0.1"` skips DNS; `"localhost"` may hit resolver → usually `127.0.0.1`.

---

## 9. Legacy C++ vs Modern C++

| Aspect | Legacy | Modern |
|--------|--------|--------|
| Resolution | `gethostbyname` (deprecated) | `getaddrinfo` / `getnameinfo` |
| HTTP client | raw sockets | `curl`, Boost.Beast, cpp-httplib |
| TLS | OpenSSL C API | TLS 1.3 libs, platform APIs |
| Async I/O | `select` | `epoll`, io_uring, coroutines + async stack |
| String handling | C buffers | `std::string`, `string_view` |

---

## 10. Cross-Language Comparison

| Aspect | C++ (POSIX) | Java | Python | Go | Rust |
|--------|-------------|------|--------|-----|------|
| TCP socket | `socket/connect` | `Socket` | `socket` module | `net.Dial` | `std::net::TcpStream` |
| HTTP server | Beast/custom | Spring/Jetty | Flask/FastAPI | `net/http` | axum/actix |
| DNS | `getaddrinfo` | `InetAddress` | `socket.getaddrinfo` | `net.LookupHost` | `ToSocketAddrs` |
| TLS | OpenSSL/Beast | JSSE | `ssl` module | `crypto/tls` | rustls |
| Concurrency | threads/epoll | thread pool | asyncio/GIL | goroutines | async/tokio |

---

## 11. Compiler Behavior & Memory Implications

- Socket code is **OS calls** — compiler sees opaque `syscall`.
- `recv` buffer must stay valid until call returns — no dangling pointers.
- **Byte order:** network **big-endian** — `htons`/`htonl`.
- Struct padding: use `sockaddr_storage` for generic addresses.

---

## 12. Performance Considerations

- **TCP slow start / congestion control** — throughput ramps.
- **Nagle's algorithm** — small writes may delay; `TCP_NODELAY` for low latency.
- **TLS handshake RTT** — TLS 1.3 1-RTT; session resumption helps.
- **DNS caching** — avoid resolve per request.
- **Zero-copy:** `sendfile`, registered buffers (advanced).
- **C10k problem:** event-driven beats thread-per-connection.

---

## 13. Common Mistakes

- Forgetting `htons` on port.
- Assuming `send` transmits all bytes — loop until done.
- Ignoring partial `recv` — stream protocol, multiple calls.
- Blocking server thread on one slow client.
- Mixing text/binary without `Content-Length` or chunked encoding.
- Certificate hostname mismatch in TLS.
- Calling `close` without reading leftover data — **RST** instead of graceful FIN.

---

## 14. Best Practices & Coding Standards

- Use `getaddrinfo` (IPv6-ready).
- Set `SO_REUSEADDR` on servers (dev restart).
- Timeouts: `SO_RCVTIMEO` / `SO_SNDTIMEO` or non-blocking + poll.
- Prefer established libraries for TLS/HTTP in production.
- Log at app layer; use **structured status codes** for REST.
- RAII wrapper for `int fd` (`unique_ptr` with custom deleter).

---

## 15. Interview Expectations & Real Industry Usage

**Expect:** TCP vs UDP; draw handshake; HTTP methods; HTTPS = HTTP+TLS; DNS purpose; REST stateless; 404 vs 500.

**Industry:** nginx/envoy terminate TLS; gRPC for internal RPC; C++ services use Beast/gRPC/custom TCP; DNS via service mesh/service discovery in k8s.

**Soundbite:** *"TCP gives me a reliable byte stream — I still need application framing for messages. HTTP is that framing for the web; TLS protects the wire. For C++ I'd use an async event loop or thread pool with a bounded queue, not unbounded thread-per-connection."*

---

## 16. FAQs

**Q: Is HTTP the same as TCP?**
**A:** No. HTTP is an **application** protocol **carried by** TCP (usually).

**Q: Why both IP and TCP?**
**A:** IP routes to hosts; TCP multiplexes **ports** and adds reliability on top of IP.

**Q: Can UDP be reliable?**
**A:** Not by itself — QUIC adds reliability over UDP.

**Q: Does `connect` do DNS?**
**A:** Only if you resolve a hostname first (`getaddrinfo`).

---

## 17. Exercises

> Solutions in [§17.7 Answer Key](#177-answer-key).

### 17.1 Multiple Choice (20)

1. TCP is:
   A) Connectionless B) Reliable byte stream C) Always faster than UDP D) Layer 2

2. TCP handshake uses:
   A) One packet B) Three-way SYN/SYN-ACK/ACK C) DNS only D) TLS only

3. Port 443 typically:
   A) HTTP cleartext B) HTTPS C) DNS D) SSH

4. UDP guarantees:
   A) Order B) Delivery C) Neither D) Both

5. `getaddrinfo` replaces:
   A) `malloc` B) `gethostbyname` C) `pthread_create` D) `fork`

6. HTTP GET should be:
   A) Idempotent B) Always body C) UDP only D) Unencrypted only

7. TLS provides:
   A) Routing B) Encryption + integrity + auth C) DNS D) Scheduling

8. DNS A record maps:
   A) Name → IPv4 B) Name → mail C) Port → host D) MAC → IP

9. REST requires:
   A) SOAP B) Stateful server sessions C) Stateless server D) TCP forbidden

10. `htons` converts:
    A) Host to network byte order B) String to int C) IP to MAC D) TLS to HTTP

11. `listen()` backlog queues:
    A) Completed connections waiting accept B) DNS C) TLS certs D) UDP datagrams

12. HTTP status 404 means:
    A) Server error B) Not found C) OK D) Redirect always

13. QUIC runs over:
    A) TCP B) UDP C) ICMP D) ARP

14. Slow client blocking worker is problem for:
    A) UDP DNS B) Thread-per-connection C) `constexpr` D) paging

15. `Connection: close` means:
    A) Keep TCP forever B) Close after response C) UDP mode D) TLS 1.3 only

16. SYN flood attacks target:
    A) DNS cache B) TCP handshake C) HTTP body D) NUMA

17. Certificate validates:
    A) Server identity B) CPU speed C) Page size D) Thread count

18. POST is typically:
    A) Idempotent B) Non-idempotent C) Same as GET D) Layer 3

19. Ephemeral port range used by:
    A) Server well-known ports B) Client outbound C) DNS root D) Kernel only

20. Partial `recv` means:
    A) UDP only B) Must call again for remaining TCP bytes C) Bug always D) TLS error

### 17.2 Output Prediction (10)

1. Server not running; client `connect` returns?
   A) Success B) Error C) Always 0 D) HTTP 404

2. `send` 100 bytes; returns 50 — you should?
   A) Stop B) Send remaining 50 C) Close socket D) DNS retry

3. HTTP/1.1 default persistent connections without `Connection: close`?
   A) Yes (keep-alive) B) No C) UDP D) TLS only

4. UDP `recvfrom` on empty blocking socket blocks?
   A) Yes (unless non-blocking) B) Never C) Returns HTTP 200 D) SIGSEGV always

5. `GET /x HTTP/1.1` missing Host header on modern servers?
   A) Always OK B) Often 400 Bad Request C) UDP D) TLS alert

6. DNS TTL expired — resolver?
   A) Refetch B) Never query again C) TCP reset D) Page fault

7. TLS sits between:
   A) IP and Ethernet B) TCP and application C) DNS and UDP D) Cache and RAM

8. REST DELETE /users/1 twice — second call idempotent?
   A) Yes (404 or 204) B) Never C) Creates user D) UDP

9. `INADDR_ANY` bind means?
   A) Remote only B) All local interfaces C) IPv6 only D) TLS

10. Example 3 first line contains?
    A) HTTP/1.1 200 B) SYN C) DNS D) TLS ClientHello only

### 17.3 Debugging (10)

1. `bind: Address already in use` on restart. Fix?
2. Client hangs on `recv`. Causes?
3. Garbled HTTP response — binary mistaken as text. Check?
4. TLS cert hostname mismatch. Fix?
5. Server works locally, fails remote — firewall/NAT?
6. Intermittent `send` failures EPIPE. Cause?
7. IPv6-only host, IPv4 client fails. Fix?
8. High latency small messages. TCP setting?
9. DNS resolves wrong region. TTL/load balancer?
10. Memory leak in server — `accept` loop without `close`. Fix?

### 17.4 Coding (10)

1. Echo server on port 8080 (TCP).
2. Client sends integer, server doubles it (binary protocol framing).
3. UDP time server — send "time", receive reply string.
4. HTTP GET parser: print status code from first line.
5. REST route table: map path+verb to handler function.
6. RAII `Socket` class wrapping fd.
7. Loop `send` until all bytes transmitted.
8. Multi-threaded server: accept + thread pool (Ch 42 queue).
9. `getaddrinfo` connect to `example.com:80` and fetch title bytes.
10. Document TCP states in comments for connect/close sequence.

### 17.5 Advanced Coding (5)

1. Non-blocking echo with `poll`/`select`.
2. Simple HTTP/1.1 server returning JSON `{"ok":true}`.
3. TLS terminator sketch using OpenSSL pseudo-code comments.
4. Rate limiter per IP (token bucket) in front of handler.
5. DNS cache with TTL in memory (stub resolver).

### 17.6 Scenario-Based & Company Questions

1. **(Amazon)** "Design URL shortener API — REST endpoints?" *Expected: POST /links, GET /:id redirect, stateless, 301/302.*
2. **(Google)** "Why TCP not UDP for web?" *Expected: reliability, ordering; QUIC exception awareness.*
3. **(Cloudflare)** "Explain TLS handshake at high level." *Expected: cert, key exchange, cipher, Finished.*
4. **(Meta)** "Thread-per-connection vs event loop?" *Expected: C10k, blocking, epoll.*
5. **(Bloomberg)** "Multicast market data — TCP or UDP?" *Expected: UDP + app sequencing; latency.*

### 17.7 Answer Key

**MCQ:** 1-B, 2-B, 3-B, 4-C, 5-B, 6-A, 7-B, 8-A, 9-C, 10-A, 11-A, 12-B, 13-B, 14-B, 15-B, 16-B, 17-A, 18-B, 19-B, 20-B.

**Output:** 1-B, 2-B, 3-A, 4-A, 5-B, 6-A, 7-B, 8-A, 9-B, 10-A.

**Debugging (brief):**
1. `SO_REUSEADDR`; kill old process; change port.
2. Server not sending/closing; blocking forever; deadlock.
3. `Content-Length`, charset, chunked encoding.
4. SAN cert, correct Host/SNI, trust store.
5. Open port, security group, bind address, NAT hairpin.
6. Peer closed — handle SIGPIPE/`MSG_NOSIGNAL`, check `send` return.
7. `getaddrinfo` with `AF_UNSPEC`, dual-stack.
8. `TCP_NODELAY`, batch writes, check Nagle.
9. Geo DNS, health checks, lower TTL for failover.
10. `close(client_fd)` per connection; RAII.

**Coding:** Standard patterns from §7; framing = length-prefix or delimiter; thread pool per Ch 42.

**Advanced/Scenario:** See rubrics in 17.6.

---

## 18. Memory Tricks

- **TCP handshake:** "**S**ay **S**yn, **S**ay **A**ck, **A**ck" → SYN, SYN-ACK, ACK.
- **OSI shortcut for web:** "**A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing" — Application (HTTP) → Transport (TCP) → Network (IP).
- **REST verbs:** **G**et read, **P**ost create, **P**ut replace, **P**atch partial, **D**elete remove — "**G**ive **P**lease **P**ut **P**atch **D**own."
- **Ports:** **80** plain HTTP, **443** **4** **S**ecure (HTTPS), **53** DNS (5+3=8 letters in domain... stretch).

---

## 19. Summary + Pointer-Based Recap

**Prose summary.** Networking stacks layer **application** protocols (HTTP, DNS) on **transport** (TCP/UDP), **network** (IP), and link. **TCP** sets up a connection with a **three-way handshake**, then delivers an **ordered reliable byte stream**. **UDP** sends datagrams without guarantees. The **sockets API** (`socket`, `bind`, `listen`, `accept`, `connect`, `send`/`recv`) is how C++ talks to the kernel. **DNS** maps names to addresses with caching and TTL. **HTTP** structures requests/responses; **HTTPS** adds **TLS** for encryption and authentication. **REST** is a stateless resource style mapped to HTTP verbs and status codes. Production servers favor **thread pools** or **event loops** over unbounded thread-per-connection.

**Pointer-based recap:**
- → **TCP** = reliable stream; **UDP** = datagrams, best-effort.
- → **Handshake** = SYN → SYN-ACK → ACK.
- → **Socket** = IP + port + protocol endpoint.
- → **DNS** = name → A/AAAA; cached by TTL.
- → **HTTPS** = HTTP + TLS on 443.
- → **REST** = stateless resources, verbs, status codes.
- → **send/recv loops** — handle partial I/O; `htons` ports.

---

## 20. Revision Notes + Cheat Sheet

```text
┌──────────────────────── NETWORKING CHEAT SHEET ─────────────────────────┐
│ TCP: reliable ordered stream | UDP: connectionless datagrams             │
│ Handshake: SYN → SYN-ACK → ACK | Teardown: FIN/ACK                     │
│ socket→bind→listen→accept (srv) | socket→connect (cli)                   │
│ getaddrinfo (not gethostbyname) | htons/htonl network byte order         │
│ HTTP: METHOD path HTTP/1.1 | Host | headers | blank | body             │
│ Verbs: GET(read) POST(create) PUT(replace) PATCH DELETE | idempotent?    │
│ Status: 200 OK 201 Created 400 401 404 500                               │
│ HTTPS = HTTP + TLS(encrypt+integrity+cert auth) port 443                 │
│ DNS: recursive resolver, A/AAAA, TTL cache                               │
│ REST: stateless, resources as URIs, representations (JSON)               │
│ Perf: TCP_NODELAY, TLS session reuse, epoll/thread pool, DNS cache       │
│ BUILD: g++ -std=c++20 -Wall -Wextra -Wpedantic file.cpp -o file          │
└───────────────────────────────────────────────────────────────────────────┘
```
