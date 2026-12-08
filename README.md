# Multi-Threaded Web Server

[![Rust](https://img.shields.io/badge/Rust-2024_Edition-orange.svg)](https://www.rust-lang.org/)
[![GitHub stars](https://img.shields.io/github/stars/kavindu-udara/multi-threaded-web-server?style=social)](https://github.com/kavindu-udara/multi-threaded-web-server/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/kavindu-udara/multi-threaded-web-server?style=social)](https://github.com/kavindu-udara/multi-threaded-web-server/fork)

A multi-threaded TCP web server written in Rust. This project is based on the
[final project from The Rust Programming Language](https://doc.rust-lang.org/book/ch21-00-final-project-a-web-server.html)
and was completed as part of learning the Rust book.

The server listens on `127.0.0.1:7878`, uses a fixed-size thread pool to handle
connections, serves HTML responses, and shuts down its workers gracefully.

## Features

- Custom thread pool with four worker threads
- FIFO job queue using `std::sync::mpsc`
- Shared receiver protected by `Arc<Mutex<...>>`
- Graceful worker shutdown when the pool is dropped
- Root and delayed-response demo routes
- Custom 404 HTML response

## Routes

| Route | Response |
| --- | --- |
| `/` | Serves `hello.html` |
| `/sleep` | Waits five seconds, then serves `hello.html` |
| Any other path | Serves `404.html` |

## Requirements

- Rust toolchain with Cargo
- Rust 2024 edition support

## Getting Started

Clone the repository and run the server:

```bash
git clone https://github.com/kavindu-udara/multi-threaded-web-server.git
cd multi-threaded-web-server
cargo run
```

Open <http://127.0.0.1:7878/> in your browser.

The server accepts two connections and then exits by design. For a second
request, open it in a separate tab or terminal.

Try the routes with:

```bash
curl http://127.0.0.1:7878/
curl http://127.0.0.1:7878/sleep
curl http://127.0.0.1:7878/missing
```

## Project Structure

```text
.
├── src/
│   ├── main.rs  # TCP listener and HTTP response handling
│   └── lib.rs   # ThreadPool and Worker implementation
├── hello.html   # Success response
├── 404.html     # Not-found response
├── Cargo.toml
└── Cargo.lock
```

## Development

Format and test the project:

```bash
cargo fmt --check
cargo test
```

Build an optimized executable:

```bash
cargo build --release
```

## How It Works

`main.rs` binds a TCP listener and creates a `ThreadPool` with four workers.
Incoming connections are sent to the pool as jobs. `lib.rs` uses a channel
sender and a shared receiver for safe worker-to-job communication. When the
`ThreadPool` is dropped, the sender is disconnected and each worker thread is
joined.

## Tags

`rust` `web-server` `tcp-server` `thread-pool` `rust-book` `multithreading`
