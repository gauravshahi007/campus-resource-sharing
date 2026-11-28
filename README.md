# Campus Resource-Sharing Network

A student-focused C console application that lets college students **borrow, lend and share resources** — books, calculators, lab equipment, sports gear, stationery and electronics — within their campus.

Demonstrates **SDG 4 (Quality Education)** and **SDG 12 (Responsible Consumption and Production)**.

---

## How to Compile & Run

### Option A — MinGW / GCC (Windows)

1. Install [MinGW-w64](https://www.mingw-w64.org/) or [TDM-GCC](https://jmeubank.github.io/tdm-gcc/).
2. Open **Command Prompt** or **PowerShell** in this folder.
3. Run:

```
gcc campus_resource_sharing.c -o campus_sharing.exe -Wall
campus_sharing.exe
```

### Option B — MSYS2 (Windows)

```bash
pacman -S mingw-w64-x86_64-gcc   # one-time install
gcc campus_resource_sharing.c -o campus_sharing.exe
./campus_sharing.exe
```

### Option C — Linux / macOS

```bash
gcc campus_resource_sharing.c -o campus_sharing
./campus_sharing
```

### Option D — Online compilers

Paste `campus_resource_sharing.c` into:
- [onlinegdb.com](https://www.onlinegdb.com/online_c_compiler) → select **C**, click Run.
- [godbolt.org](https://godbolt.org) → x86-64 gcc, `-Wall`

---

## Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | Add Resource | List any item you own and are willing to share with availability days and estimated value |
| 2 | View Resources | Browse all currently available items |
| 3 | Search | Search by keyword, category, lender roll number or resource ID |
| 4 | Borrow | Submit a borrow request; system tracks lender + borrower details and sets a return deadline |
| 5 | Return | Mark an item returned; availability is instantly restored |
| 6 | View Requests | See all borrow requests with status filters (All / Active / Returned) |
| 7 | My Lent Items | See all items you listed and who currently has each |
| 8 | My Borrowed Items | See your full borrow history |
| 9 | Auto-Match | Type a keyword and get instantly matched to available resources |
| 10 | Statistics | End-of-session dashboard — total items shared, students helped, purchases avoided, CO₂ proxy |

---

## Data Files

| File | Contents |
|------|----------|
| `resources.dat` | Binary-serialised resource records |
| `requests.dat` | Binary-serialised borrow/return records |
| `statistics.dat` | Cumulative session statistics |

All three files are auto-created on first run in the same folder as the executable.

---

## C Concepts Used

- **Structures** — `Resource`, `Request`, `Statistics`
- **Arrays** — fixed-size arrays of structs, up to 200 resources / 400 requests
- **Functions** — modular design: each menu option is a separate function
- **File Handling** — `fopen/fread/fwrite/fclose` for persistent binary storage
- **Loops & Conditionals** — search, match, filter, display logic
- **String functions** — `strcpy`, `strncpy`, `strstr`, `strcmp`, `strcasecmp`
- **Time functions** — `time()`, `localtime()`, `strftime()` for dated records

---

## SDG Alignment

**SDG 4 · Quality Education**  
Every student — regardless of budget — gets access to textbooks, calculators, lab equipment and study materials through peer sharing. The statistics screen shows *students helped*.

**SDG 12 · Responsible Consumption & Production**  
Resources circulate instead of being bought once and discarded. The statistics screen shows *estimated purchases avoided* and a *CO₂ proxy* (0.42 kg per borrow operation).

---

## Project Structure

```
campus resource sharer/
├── campus_resource_sharing.c   ← single-file C program (~700 lines)
├── README.md                   ← this file
├── resources.dat               ← auto-created at runtime
├── requests.dat                ← auto-created at runtime
└── statistics.dat              ← auto-created at runtime
```
