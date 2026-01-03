# Tiny Project (Ada)

Tiny is a simple language (`.tiny`) for managing in-memory database tables.  
This project is implemented in **Ada**.

## Project Structure

├─ src/tiny/
│ ├─ main.adb # Program entry point (REPL / file runner)
│ ├─ parser.adb # Parses .tiny commands
│ ├─ executor.adb # Executes commands on in-memory DB
│ └─ database.adb # Stores tables/rows
├─ tiny/
│ └─ example.tiny # Tiny language source file
├─ README.md
├─ LICENSE # MIT License
└─ Makefile # Build configuration

## How to Run

1. Make sure you have **GNAT Ada compiler** installed.  
2. From project root:

```bash
make
./tiny_project
