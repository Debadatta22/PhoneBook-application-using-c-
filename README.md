# PhoneBook-application-using-c-
A Self made C++ Project using greeksforgreeks learning.


<div align="center">

# 📒 Phonebook Application

### A Feature-Rich Contact Management System Built in C++

[![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Platform](https://img.shields.io/badge/Platform-Cross--Platform-brightgreen?style=for-the-badge&logo=linux&logoColor=white)](https://www.onlinegdb.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Build](https://img.shields.io/badge/Build-Passing-success?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/)
[![Standard](https://img.shields.io/badge/Standard-C%2B%2B17-blue?style=for-the-badge)](https://en.cppreference.com/w/cpp/17)

<br/>

<p align="center">
  <a href="https://drive.google.com/file/d/1-YH8zvbPRjkosHx6BilhpV_KOqg0iT_Y/view?usp=sharing">
    <img src="https://img.shields.io/badge/Access-Code%20File%20Solution-0A66C2?style=for-the-badge&logo=google-drive&logoColor=white" />
  </a>
</p>


*A complete, production-grade phonebook application featuring Binary Search Trees, multithreaded auto-save, persistent file storage, full CRUD operations, sorting algorithms, and a rich terminal interface — all in a single compilable C++ file.*

<br/>

```
  ╔══════════════════════════════════════════╗
  ║       📒  PHONEBOOK APPLICATION          ║
  ║      Built with BST + File Handling      ║
  ╚══════════════════════════════════════════╝
```

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture & Tech Stack](#-architecture--tech-stack)
- [Data Structures & Algorithms](#-data-structures--algorithms)
- [Project Structure](#-project-structure)
- [Class Design (OOP)](#-class-design-oop)
- [Menu Options](#-menu-options)
- [File Storage Format](#-file-storage-format)
- [How to Run](#-how-to-run)
- [Sample Walkthrough](#-sample-walkthrough)
- [Edge Cases Handled](#-edge-cases-handled)
- [Future Enhancements](#-future-enhancements)

---

## 🌟 Overview

The **Phonebook Application** is a fully functional contact management system designed to store, organize, search, and retrieve personal and business contact information. Built entirely in **C++17**, it demonstrates advanced concepts including Binary Search Trees, multithreading, object-oriented design, and file-based persistent storage — all running seamlessly in a terminal environment.

> **Design Goal:** Demonstrate real-world software engineering principles (OOP, DSA, multithreading, file I/O) in a single, self-contained C++ application that compiles and runs anywhere — including online compilers like GDB Online.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📇 **Contact CRUD** | Add, View, Update, Delete contacts with full field support |
| 🔍 **Multi-mode Search** | Search by Name (BST), Phone (partial), Group, or ID |
| 🔤 **Multi-mode Sort** | Sort contacts by Name (A–Z via BST), Phone number, or Group |
| 🌳 **BST Indexing** | Binary Search Tree maintains alphabetical order automatically |
| 💾 **Persistent Storage** | Contacts survive restarts via pipe-delimited file storage |
| 🔄 **Auto-save** | Background thread auto-saves every 30 seconds silently |
| 🏷️ **Groups / Categories** | Organize contacts as Family, Friend, Work, or custom groups |
| 📊 **Statistics** | Live count of total contacts and per-group breakdown |
| 📤 **Export** | Export all contacts to a human-readable `.txt` file |
| 📥 **Import** | Bulk-import contacts from a pipe-delimited CSV file |
| 🎭 **Sample Data** | Instantly load 8 demo contacts for testing |
| 🗑️ **Safe Delete** | Preview contact + type confirmation before deleting |
| 🚫 **Duplicate Detection** | Prevents duplicate phone numbers across all entries |

---

## 🏗️ Architecture & Tech Stack

```
┌─────────────────────────────────────────────────────────────┐
│                    PHONEBOOK APPLICATION                     │
├──────────────┬──────────────┬──────────────┬────────────────┤
│  OOP Layer   │  DSA Layer   │  I/O Layer   │ Thread Layer   │
│              │              │              │                │
│  • Contact   │  • BST       │  • File      │  • std::thread │
│  • BST       │  • inorder   │    Handler   │  • std::mutex  │
│  • FileHndlr │  • search    │  • CSV I/O   │  • Auto-save   │
│  • Phonebook │  • std::sort │  • Export    │  • Lock Guard  │
└──────────────┴──────────────┴──────────────┴────────────────┘
```

### Technology Breakdown

| Technology | Implementation Details |
|---|---|
| **C++17** | Core language with structured bindings, `std::filesystem` concepts, modern STL |
| **OOP & Encapsulation** | `Contact`, `BST`, `FileHandler`, `Phonebook` classes with private members and public interfaces |
| **Binary Search Tree** | Custom BST for alphabetically sorted name indexing and recursive keyword search |
| **File Handling** | Pipe-delimited (`\|`) persistent flat-file storage; auto-loaded on startup, saved on every write |
| **Multithreading** | `std::thread` runs a background auto-save worker; `std::mutex` + `std::lock_guard` protect shared data |
| **Sorting Algorithms** | BST inorder traversal (name sort); `std::sort` with lambda comparators (phone/group sort) |
| **Searching** | BST recursive substring search (name); linear scan with `string::find` (phone, group, ID) |
| **DBMS Concepts** | CRUD operations, unique ID auto-increment, duplicate detection, referential consistency |

---

## 🧩 Data Structures & Algorithms

### 1. Binary Search Tree (BST)

The BST is the backbone of the search and display system. Contacts are keyed by **lowercase name** for case-insensitive ordering.

```
         Henry Clark
        /            \
   Carol W.         Grace Lee
   /      \         /        \
Alice J.  David B. Eve D.    Frank W.
```

| Operation | Complexity |
|---|---|
| Insert | O(log n) average, O(n) worst |
| Name Search (substring) | O(n) — full traversal needed for partial match |
| Inorder Traversal (sorted display) | O(n) |
| Rebuild on update/delete | O(n log n) |

**BST Methods:**
```cpp
void insert(const Contact& c);              // Insert by name key
vector<Contact> inorderList() const;        // Alphabetical listing
vector<Contact> searchName(const string&);  // Substring name search
void clear();                               // Full tree deallocation
```

### 2. Sorting Algorithms

Three sort modes available using different strategies:

```cpp
// Sort by Name — BST inorder traversal (O(n))
vector<Contact> getAllSortedByName();

// Sort by Phone — std::sort with lambda (O(n log n))
sort(v.begin(), v.end(), [](const Contact& a, const Contact& b){
    return a.phone < b.phone;
});

// Sort by Group — std::sort with case-insensitive lambda (O(n log n))
sort(v.begin(), v.end(), [](const Contact& a, const Contact& b){
    // lowercase comparison
});
```

### 3. Search Strategies

| Search Type | Method | Data Structure |
|---|---|---|
| By Name | Recursive BST traversal with `string::find` | BST |
| By Phone | Linear scan with partial match | `std::vector` |
| By Group | Linear scan with lowercase comparison | `std::vector` |
| By ID | Linear index scan | `std::vector` |

### 4. Thread Safety Model

```
Main Thread                    Auto-Save Thread
    │                               │
    ├──[mutex lock]                 ├──[30s sleep]
    ├──[modify contacts]            ├──[pb->save()]
    ├──[mutex unlock]               ├──[30s sleep]
    │                               └──...
    └──[UI loop]
```

All shared data access in `Phonebook` methods uses `std::lock_guard<std::mutex>` to prevent race conditions.

---

## 📁 Project Structure

```
phonebook/
│
├── phonebook.cpp          # Complete single-file application
│
├── phonebook_data.txt     # Auto-generated persistent storage (pipe-delimited)
│                          # Format: id|name|phone|email|address|group|createdAt
│
└── README.md              # This file
```

> **Single-file design:** The entire application — all classes, logic, and UI — lives in one `.cpp` file for maximum portability and ease of compilation on any platform or online compiler.

---

## 🎨 Class Design (OOP)

### Class Hierarchy

```
┌─────────────────────────────────────────────────────────────────┐
│                         Contact                                  │
│  + id: int          + name: string      + phone: string          │
│  + email: string    + address: string   + group: string          │
│  + createdAt: string                                             │
│  + toCSV(): string                                               │
│  + fromCSV(line): Contact  [static]                              │
│  + display(): void                                               │
└─────────────────────────────────────────────────────────────────┘
          ▲                              ▲
          │ contains                     │ indexes
┌─────────────────────┐     ┌────────────────────────┐
│        BST          │     │      FileHandler        │
│  - root: BSTNode*   │     │  - filename: string     │
│  + insert()         │     │  + saveAll()            │
│  + inorderList()    │     │  + loadAll()            │
│  + searchName()     │     └────────────────────────┘
│  + clear()          │                ▲
└─────────────────────┘                │ uses
          ▲                            │
          └──────────┐      ┌──────────┘
                     │      │
              ┌──────────────────────┐
              │      Phonebook       │  ◄── Core orchestrator
              │  - contacts: vector  │
              │  - bst: BST          │
              │  - fh: FileHandler   │
              │  - mtx: mutex        │
              │  - nextId: int       │
              │  + addContact()      │
              │  + deleteContact()   │
              │  + updateContact()   │
              │  + searchByName()    │
              │  + searchByPhone()   │
              │  + searchByGroup()   │
              │  + getAllSorted*()   │
              │  + exportToTxt()     │
              │  + importFromCSV()   │
              └──────────────────────┘
```

### Key Design Patterns

| Pattern | Usage |
|---|---|
| **Encapsulation** | All `Phonebook` internals are private; only public methods exposed |
| **RAII** | `lock_guard` ensures mutex is released even on exceptions |
| **Factory Method** | `Contact::fromCSV()` static method parses serialized contact |
| **Observer (lite)** | Auto-save thread monitors shared state via pointer |
| **Single Responsibility** | `FileHandler` handles only I/O; `BST` handles only indexing |

---

## 📋 Menu Options

```
  ┌─────────────────────────────────────────┐
  │              MAIN MENU                  │
  ├─────────────────────────────────────────┤
  │   1.  Add Contact                       │
  │   2.  View All Contacts                 │
  │   3.  Search Contact                    │
  │   4.  Update Contact                    │
  │   5.  Delete Contact                    │
  │   6.  Statistics                        │
  │   7.  Export to File                    │
  │   8.  Import from File                  │
  │   9.  Load Sample Data (Demo)           │
  │   10. Clear All Contacts                │
  │   0.  Exit                              │
  └─────────────────────────────────────────┘
```

### Detailed Option Guide

#### `1` — Add Contact
Prompts for: **Full Name**, **Phone**, **Email**, **Address**, **Group**
- Validates that name and phone are non-empty
- Checks for **duplicate phone numbers** before inserting
- Inserts into BST and persists to file immediately
- Animated "Adding..." feedback

#### `2` — View All Contacts
Offers 3 sort modes:
- **By Name (A–Z)** — BST inorder traversal
- **By Phone** — lexicographic sort
- **By Group** — alphabetical group sort

#### `3` — Search Contact
Four search modes:
- **By Name** — BST recursive substring match (case-insensitive)
- **By Phone** — partial phone number match
- **By Group** — exact group filter
- **By ID** — direct ID lookup

#### `4` — Update Contact
- Looks up contact by ID, displays current values
- Each field shown in `[current value]` format
- Leave any field **blank to keep** the existing value
- BST is rebuilt and file is saved after update

#### `5` — Delete Contact
- Fetches and **displays the contact** before deletion
- Requires typing **`yes`** to confirm
- Removes from both `vector` and BST index

#### `6` — Statistics
Displays:
- Total number of contacts
- Per-group breakdown (Family / Friend / Work / Other / custom)

#### `7` — Export to File
- Exports all contacts (alphabetically sorted) to a `.txt` file
- Human-readable format with labeled fields
- Includes total count header

#### `8` — Import from File
Expected file format (one contact per line):
```
name|phone|email|address|group
Alice Johnson|+91-9876543210|alice@email.com|12 Park St|Friend
```
- Skips duplicates based on phone number
- Returns count of successfully imported contacts

#### `9` — Load Sample Data
Instantly loads **8 pre-defined contacts** across all groups for quick demo and testing.

#### `10` — Clear All Contacts
- Shows current contact count
- Requires typing **`DELETE ALL`** exactly to confirm
- Resets ID counter to 1

---

## 💾 File Storage Format

Contacts are stored in `phonebook_data.txt` using pipe-delimited records:

```
id|name|phone|email|address|group|createdAt
```

### Example File Content

```
1|Alice Johnson|+91-9876543210|alice@email.com|12 Park St, Mumbai|Friend|2025-08-14 10:30
2|Bob Smith|+91-9123456789|bob@work.com|45 Office Rd, Delhi|Work|2025-08-14 10:30
3|Carol Williams|+91-9988776655|carol@email.com|78 Lake Ave, Pune|Family|2025-08-14 10:31
```

### Storage Properties

| Property | Detail |
|---|---|
| **Format** | Pipe-delimited (`\|`) flat file |
| **Encoding** | Plain UTF-8 text |
| **Auto-load** | Read on application startup |
| **Write policy** | Write-through (saved on every mutation) |
| **Auto-save** | Background thread saves every 30 seconds |
| **Corruption handling** | Malformed lines silently skipped on load |

---

## ▶️ How to Run

### Option A — GDB Online Compiler (Recommended for Quick Start)

1. Go to **[https://www.onlinegdb.com](https://www.onlinegdb.com)**
2. Set the language dropdown to **C++17**
3. Paste the full contents of `phonebook.cpp`
4. Click **▶ Run**
5. Interact with the menu by typing numbers in the terminal input box

> ⚠️ **Note:** File storage (options 7, 8) may have limited functionality on online compilers. All in-memory operations (Add, View, Search, Sort, Stats) work fully.

---

### Option B — Local Compilation (Linux / macOS)

```bash
# Clone or download the file
git clone https://github.com/yourusername/phonebook-cpp.git
cd phonebook-cpp

# Compile with C++17 and pthreads
g++ -std=c++17 -pthread -o phonebook phonebook.cpp

# Run
./phonebook
```

### Option C — Local Compilation (Windows)

```cmd
:: Using MinGW / g++
g++ -std=c++17 -pthread -o phonebook.exe phonebook.cpp

:: Run
phonebook.exe
```

### Option D — Using Makefile

```makefile
CXX      = g++
CXXFLAGS = -std=c++17 -pthread -Wall -O2
TARGET   = phonebook
SRC      = phonebook.cpp

all: $(TARGET)

$(TARGET): $(SRC)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(SRC)

clean:
	rm -f $(TARGET) *.txt
```

```bash
make
./phonebook
```

### Compiler Requirements

| Requirement | Minimum Version |
|---|---|
| **g++** | 7.0+ |
| **C++ Standard** | C++17 |
| **pthread** | Required for `std::thread` on Linux/macOS |
| **OS** | Windows / Linux / macOS / Online Compiler |

---

## 🧪 Sample Walkthrough

```
# 1. Launch the application
./phonebook

# 2. Load sample data (option 9)
Enter choice: 9
  ✓ Added 8 sample contacts.

# 3. View all sorted by name (option 2 → 1)
Enter choice: 2
  Sort by: 1) Name  2) Phone  3) Group
  Choose (default=1): 1

  ID    Title                 Username              Category
  ──────────────────────────────────────────────────
  1     Alice Johnson         +91-9876543210         Friend
  2     Bob Smith             +91-9123456789         Work
  3     Carol Williams        +91-9988776655         Family
  ...

# 4. Search by name (option 3 → 1)
Enter choice: 3
  Search by: 1) Name  2) Phone  3) Group  4) ID
  Choose (1-4): 1
  Enter name keyword: ali
  → Finds "Alice Johnson"

# 5. Add a new contact (option 1)
Enter choice: 1
  Full Name    : John Doe
  Phone Number : +91-9999999999
  Email        : john@email.com
  Address      : 101 Main St, Kolkata
  Groups: 1) Family  2) Friend  3) Work  4) Other
  Choose group: 2
  ✓ Contact added successfully!
```

---

## 🛡️ Edge Cases Handled

| Edge Case | Handling |
|---|---|
| **Empty name/phone** | Validated before insertion with error message |
| **Duplicate phone** | Checked against all existing contacts; rejected with notice |
| **Invalid ID for update/delete** | Returns "not found" message gracefully |
| **Corrupt file lines** | Wrapped in `try-catch`; malformed lines silently skipped |
| **Empty import file** | Returns 0 imports; no crash |
| **Non-integer input for ID** | `try-catch` on `stoi`; re-prompts until valid |
| **BST rebuild on delete** | Full BST rebuilt to remove stale nodes after deletion |
| **Thread race condition** | All contact vector access protected by `std::mutex` |
| **File not found on load** | Returns empty vector; application starts fresh |
| **Clear all confirmation** | Requires exact string `"DELETE ALL"` — typos ignored |

---

## 🚀 Future Enhancements

- [ ] **GUI Frontend** — Qt or wxWidgets graphical interface
- [ ] **Password-protected contacts** — Hide sensitive contacts behind a PIN
- [ ] **Cloud sync** — REST API integration for remote backup
- [ ] **Contact photos** — Base64-encoded image storage in extended fields
- [ ] **Birthday reminders** — Date field + reminder alert system
- [ ] **Regex search** — Pattern-based phone/email search
- [ ] **vCard import/export** — Standard `.vcf` format support
- [ ] **SQLite backend** — Replace flat file with embedded database
- [ ] **AVL Tree** — Self-balancing BST for guaranteed O(log n) operations
- [ ] **Contact merging** — Detect and merge near-duplicate entries

---

## 📜 License

```
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

## 🙏 Acknowledgements

- **C++ Standard Library** — `<thread>`, `<mutex>`, `<algorithm>`, `<fstream>` for core functionality
- **ISO C++17** — Structured bindings and modern language features
- **GDB Online** — Platform for easy browser-based compilation and testing
- **Open Source Community** — Inspiration from classic data structures textbooks

---

<div align="center">

**Made with ❤️ in C++17**

[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus)](https://isocpp.org/)
[![BST](https://img.shields.io/badge/Data%20Structure-BST-orange?style=flat-square)](https://en.wikipedia.org/wiki/Binary_search_tree)
[![Threads](https://img.shields.io/badge/Multithreading-std%3A%3Athread-blueviolet?style=flat-square)](https://en.cppreference.com/w/cpp/thread/thread)
[![File I/O](https://img.shields.io/badge/Storage-File%20Handling-green?style=flat-square)](https://en.cppreference.com/w/cpp/io/basic_fstream)

*⭐ Star this repo if you found it helpful!*

</div>
