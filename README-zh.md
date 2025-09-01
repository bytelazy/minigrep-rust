# Minigrep-Rust 中文说明

这是一个简单的 Rust 项目，旨在帮助初学者熟悉 Rust 的基本语法和常用功能。通过实现一个简易的文本搜索工具，项目涵盖了文件读取、字符串处理、错误处理、命令行参数解析等 Rust 核心概念。

---

## 功能

- **基本搜索**：在给定文本中查找包含指定查询字符串的行。  
- **大小写不敏感搜索**：在文本中查找指定查询字符串时忽略大小写。

---

## 项目结构

````

minigrep-rust/
├── src/
│   ├── main.rs          # 主程序入口
│   └── lib.rs           # 核心功能实现
├── Cargo.toml           # 项目配置文件
├── README.md            # 项目说明（英文）
├── README-zh.md         # 项目说明（中文）
└── poem.txt             # 示例文本

````

---

## 安装与运行

1. 克隆项目：

```bash
git clone https://github.com/bytelazy/minigrep-rust.git
cd minigrep-rust
````

2. 构建并运行：

```bash
cargo run
```

默认情况下，程序会读取 `poem.txt` 文件，并在其中查找包含 `"duct"` 的行。

3. 运行示例：

```bash
cargo run duct
```

输出：

```
safe, fast, productive.
Duct tape.
```

---

## 测试

项目包含基本单元测试，可以用以下命令运行所有测试：

```bash
cargo test
```

---

## 贡献

欢迎提交问题、建议或拉取请求。请确保在提交之前运行所有测试，并遵循 Rust 的编码规范。


