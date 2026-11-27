# 🚢 GoldFile 

> *"UI Library? Who needs a UI Library?! We're building our own engine from scratch, Trainer-san!"* — GoldShip

![Confused Gold Ship](https://cdn.cdnstep.com/S2avKgB9SUVfsUQxBqN2/cover.thumb256.webp)
---

## 🧐 What is this?!

**GoldFile** is a super lightweight TUI (Text User Interface) File Manager.

What makes it special? **WE DON'T USE ANY UI LIBRARIES AT ALL!**
Usually, people build TUIs using `bubbletea` or `tview`, which are heavy as heck. GoldFile? **Nope.** We wrote our own *Render Engine* using pure **ANSI Escape Codes**. The result? An app that flies as fast as Gold Ship when she's actually in the mood to run! 🚀💨

## ✨ Key Features (The Gold Specs)

- **🧠 Smart Recursive Search:**
    Not just searching by filename—it digs deep into **File Contents** (Content Grep) and traverses nested subfolders!
- **🔍 Multi-Filter Logic:**
    Use comma (`,`) logic for layered filtering.
    Example: `main, .go, import` 👉 Finds `main.go` files containing the word `import`. *Pretty smart, right?* 🧐
- **⚡ Zero Bloat UI:**
    The interface is crafted manually pixel-by-pixel (well, char-by-char) in the terminal. Zero weird dependencies.
- **🛡️ Anti-Lag Protocol:**
    Searches automatically skip "Cursed Folders" like `node_modules`, `.git`, or `vendor`. Your laptop won't freeze!
- **🖼 Image Preview (Waifu Support):**
    Preview images directly inside your terminal via `chafa`.
- **🏎 Vim-Style Navigation:**
    Zip around effortlessly using `j` and `k`.

---

## 🚀 Installation

Make sure you already have **Go** (Golang) installed.

1.  **Clone & Enter Directory:**
    ```bash
    git clone [https://github.com/your-username/goldfile.git](https://github.com/your-username/goldfile.git)
    cd goldfile
    ```

2.  **Build Binary:**
    ```bash
    go build -o goldfile
    ```

3.  **Run:**
    ```bash
    ./goldfile
    ```

> **Note:** Install `chafa` first if you want image previews (`sudo apt install chafa`).

---

## 🎮 Controls (Cheatsheet)

| Key | Function | Gold Ship's Commentary |
| :--- | :--- | :--- |
| `j` / `↓` | Down | Full throttle downward! |
| `k` / `↑` | Up | Hit the brakes, heading back up! |
| `/` | **SEARCH MODE** | *Serious Mode On* 🧐 |
| `Enter` | Open Folder/File | Coming right in! |
| `Backspace` | Back (Parent Dir) | Backing up nice and slow. |
| `Tab` | Preview File | Take a quick peek inside. |
| `q` | Quit | Bye-bye, Trainer-san! 👋 |

---

## 🔍 How to Use Search
When you press `/`, a yellow bar will appear at the bottom.

1.  **Search by Name:** Type `json` -> Displays all `.json` files.
2.  **Search File Contents:** Forgot the filename but remember what's inside? Just type a variable name, like `AppState`. Found it!
3.  **Deadly Combo:** Type `utils, .go` -> Finds all `.go` files inside the `utils` folder/subfolders.

---

## 📜 License

This project is licensed under the **GNU General Public License v2.0 (GPLv2)**.
That means: You're free to use, modify, and distribute this software (even to wrap street snacks), **as long as** any modified versions or derivative works remain open-source under the exact same GPLv2 license—and don't forget to credit the original creator (and GoldShip)!

```text
GoldFile - Lightweight TUI File Manager
Copyright (C) 2025 [Kitsunesan13]

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.
