# CPP-Crawler

A CLI-driven C++ Depth-First Search (DFS) web crawler and basic SEO keyword indexer.


> **Important Prerequisites:** Compiling from source requires the external custom libraries referenced via relative paths (`../../../My Libraries/String_Lib/header.h` and `../../../My Libraries/Generic_C++_Hash_Map/generic_libs/header.h`) as well as `wget` on your `PATH`.

## What It Does

`CPP-Crawler` recursively crawls web pages starting from a seed URL, downloads HTML pages locally, extracts hyperlinks, and builds a keyword-to-URL inverted index so you can search for indexed terms across crawled pages.

## How It Works

The project is organized into progressive modules (`Day_1` through `Day_5`) wired together by `main.cpp`:

1. **`WgetClass` (`Day_1/lib/`)**: Downloads target pages via `wget`, generates unique `.html` filenames using `time(0)`, `clock()`, and `getpid()`, and logs URL-to-file mappings in `logfile.txt`.
2. **`CrawlClass` (`Day_2_3/lib/`)**: Runs recursive DFS crawling up to `<depth>` and `<maxCount>` links per page, normalizes URLs, filters non-HTML assets (`.css`, `.js`, `.png`, etc.), tracks visited URLs with a custom `Hash_map<char *, int>`, and parses `<a href=...>` links.
3. **`Keywords` (`Day_4/libs/`)**: Extracts text from `<body>...</body>`, strips HTML tags and common stop-words, identifies the top keyword per page, and writes `keyword -> url1,url2,...` entries to `keywordIndex.txt`.
4. **`SEO` (`Day_5/lib/`) & `main.cpp`**: Wraps crawling, keyword lookup, and data cleanup in an interactive 4-option CLI menu.

## Execution on Linux

### Prerequisites
- `g++` (C++ compiler)
- `wget` installed and available on `PATH`

### Compile & Run
```bash
g++ main.cpp -o crawler
./crawler <url> <dir_name> <depth> <maxCount>
```

## Execution on Windows

### Using the Prebuilt Binary
The repository includes a prebuilt 64-bit Windows console executable (`maanik_sir_Crawler.exe`):
```cmd
maanik_sir_Crawler.exe <url> <dir_name> <depth> <maxCount>
```

### Notes for Building/Running from Source on Windows
The C++ source uses POSIX headers (`<unistd.h>`, `realpath()`) and `system()` calls (`mkdir -p`, `wget`, `touch`, `rm -rf`). To compile or run from source on Windows, use **WSL**, **MSYS2**, or **Git Bash/Cygwin** with `g++` and GNU/POSIX utilities (`wget`, `rm`, `touch`, `mkdir`) on `PATH`.

## CLI Usage & Interactive Menu

Example invocation:
```bash
./crawler https://example.com ./crawl_data 2 5
```

Once started, the program presents an interactive menu:
1. **Crawl Website** — Runs DFS crawl from the seed URL and updates `keywordIndex.txt`.
2. **Delete Old Crawl Data** — Removes downloaded HTML files, `logfile.txt`, and `keywordIndex.txt`.
3. **Search Keyword** — Looks up a keyword in `keywordIndex.txt` and prints matching URLs.
4. **Exit** — Exits the application.

## Output Files

- **`logfile.txt`**: Maps each crawled URL to its downloaded local `.html` file path.
- **`keywordIndex.txt`**: Stores extracted keywords mapped to the list of URLs where they appear.

## Repository Structure

```text
CPP-Crawler/
├── main.cpp                        # Entry point & CLI menu
├── Makefile                        # Linux build configuration
├── maanik_sir_Crawler.exe          # Prebuilt Windows x86-64 binary
├── Day_1/                          # WgetClass (page downloader)
├── Day_2_3/                        # CrawlClass (recursive DFS & URL tracking)
├── Day_4/                          # Keywords (HTML stripping & frequency index)
└── Day_5/                          # SEO (high-level crawl/search wrapper)
```
