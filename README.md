# CPP-Crawler

A CLI-driven C++ Depth-First Search (DFS) web crawler and basic SEO keyword indexer.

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
