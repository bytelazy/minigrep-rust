# Minigrep-Rust

<!-- 中文版本提示 -->
<p align="right">
  🌏 <a href="README-zh.md">中文说明 / Chinese Version</a>
</p>

This is a simple Rust project designed to help beginners get familiar with Rust’s basic syntax and common features. By implementing a small text search tool, it covers key Rust concepts like file reading, string processing, error handling, and command-line argument parsing.

> ⚠️ For Chinese readers, you can read the Chinese version here: [README-zh.md](README-zh.md)

---

## Features

- **Basic search**: Search for lines containing a given query string.
- **Case-insensitive search**: Search for lines ignoring letter case.

---

## Project Structure

```

minigrep-rust/
├── src/
│   ├── main.rs          # Main program entry
│   └── lib.rs           # Core functionality
├── Cargo.toml           # Project configuration
├── README.md            # Project description (English)
├── README-zh.md         # Project description (Chinese)
└── poem.txt             # Example text

````

---

## Installation & Running

1. Clone the project:

```bash
git clone https://github.com/bytelazy/minigrep-rust.git
cd minigrep-rust
````

2. Build and run:

```bash
cargo run
```

By default, the program reads `poem.txt` and searches for lines containing `"duct"`.

3. Run an example:

```bash
cargo run duct
```

Output:

```
safe, fast, productive.
Duct tape.
```

---

## Testing

The project includes basic unit tests. Run all tests with:

```bash
cargo test
```

---

## Contributing

Feel free to submit issues, suggestions, or pull requests. Please make sure all tests pass before submitting, and follow Rust’s coding conventions.



---
