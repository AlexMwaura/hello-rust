# 🦀 Rust Beginner’s Toolkit

## 📌 Overview
This is a beginner-friendly guide and example project to help you get started with the **Rust programming language**.  
The toolkit shows how to install Rust, set up a project with Cargo, and run a simple **Hello World CLI app**.

---

## 🎯 Objective
- Learn how to install and set up Rust on your system (macOS).  
- Create and run a minimal Rust project.  
- Document common issues and fixes for beginners.  

---

## ⚡ Quick Summary of Rust
Rust is a **systems programming language** known for memory safety and high performance.  
It’s used in operating systems, cloud infrastructure, and even game engines.  
Real-world example: **Amazon Web Services (AWS)** uses Rust for cloud services due to its reliability and speed.  

---

## 🖥️ System Requirements
- OS: macOS  
- Tools:
  - [Rustup](https://rustup.rs/) (installer + version manager)  
  - Cargo (comes with Rustup)  
  - VS Code (recommended) with the `rust-analyzer` extension  

---

## ⚙️ Installation & Setup

### Install Rust
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Verify Installation
```bash
rustc --version
cargo --version
```

### Create New Project
```bash
cargo new hello_rust
cd hello_rust
```

---

## 🚀 Minimal Working Example

**File:** `src/main.rs`
```rust
fn main() {
    println!("Hello, Rust World!");
}
```

**Run the app:**
```bash
cargo run
```

**Expected Output:**
```
Hello, Rust World!
```

---

## 🛠️ Common Issues & Fixes
- **Error:** `cargo: command not found` → **Fix:** Restart terminal or check PATH.  
- **Error:** Permission issues on install → **Fix:** Use `sudo` if required (not common on macOS).  
- **Issue:** No changes when running → **Fix:** Save `main.rs` before `cargo run`.  

---

## 📚 References
- [Official Rust Book](https://doc.rust-lang.org/book/)  
- [Rust Playground](https://play.rust-lang.org/)  
- [Rust Standard Library Docs](https://doc.rust-lang.org/std/)  
- [Rust Analyzer (VS Code extension)](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)  

---

## ✅ Conclusion
This project demonstrates the simplest way to get started with Rust on macOS.  
Once you’ve run your first “Hello, Rust World!”, you’re ready to explore Rust’s powerful features like ownership, borrowing, and building real-world applications.
