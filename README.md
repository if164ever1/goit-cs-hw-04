# Search Engine - Threading vs Multiprocessing

## Project Description

This project implements a keyword search engine that demonstrates the performance differences between threading and multiprocessing approaches in Python. The script searches for specified keywords in text files and compares the execution time of both concurrent programming methods.

### Features

- **Threading-based search**: Uses `concurrent.futures.ThreadPoolExecutor` for parallel processing
- **Multiprocessing-based search**: Uses `multiprocessing.Process` and `Queue` for parallel processing
- **Performance comparison**: Shows execution time for both approaches
- **Error handling**: Gracefully handles file reading errors
- **Unicode support**: Reads files with UTF-8 encoding

## Requirements

- Python 3.6 or higher
- No external dependencies (uses only standard library)

## File Structure

```
goit-cs-hw-04/
├── search_engeen.py    # Main search engine script
├── file1.txt          # Simple test file
├── test_file.txt      # Complex test file
└── README.md          # This file
```

## How to Run

### Basic Usage

```bash
python search_engeen.py <file_path> <keyword1> [<keyword2> ...]
```

### Parameters

- `file_path`: Path to the text file to search in
- `keyword1, keyword2, ...`: One or more keywords to search for

## Test Examples

### Test 1: Simple search with file1.txt

```bash
python search_engeen.py file1.txt apple banana
```

**Expected output**: Both keywords should be found, with timing comparisons between threading and multiprocessing.

### Test 2: Complex search with test_file.txt

```bash
python search_engeen.py test_file.txt python programming
```

**Expected output**: Should find both "python" and "programming" with performance metrics.

### Test 3: Multiple keywords search

```bash
python search_engeen.py test_file.txt algorithm data structure performance
```

**Expected output**: Shows which keywords are found and timing comparison.

### Test 4: Case-sensitive search

```bash
python search_engeen.py test_file.txt Python ALGORITHM
```

**Expected output**: Demonstrates case-sensitive matching (may find fewer results).

### Test 5: Non-existent keywords

```bash
python search_engeen.py test_file.txt nonexistent keyword123
```

**Expected output**: Should show no matches found but still display timing information.

## Understanding the Output

The script provides:

1. **File information**: Shows which file is being searched
2. **Keywords**: Lists all keywords being searched for
3. **Threading results**: Shows execution time and number of files where each keyword was found
4. **Multiprocessing results**: Shows execution time and results for the multiprocessing approach
5. **Validation**: Confirms that both methods produce identical results

### Sample Output

```
Searching in file: test_file.txt
Searching for keywords: python, programming

Threading results (time: 0.0012s):
  python: found in 1 files
  programming: found in 1 files

Multiprocessing results (time: 0.0156s):
  python: found in 1 files
  programming: found in 1 files

Validation: Results match
```

## Performance Notes

- **Threading** is typically faster for I/O-bound tasks like file reading
- **Multiprocessing** may have higher overhead for small files due to process creation
- Performance differences become more apparent with larger files or multiple files
- Results validation ensures both methods produce identical outcomes

## Error Handling

The script handles common errors:
- Invalid file paths
- File reading permissions
- Encoding issues
- Missing command line arguments

## Educational Purpose

This project demonstrates:
- Concurrent programming concepts in Python
- Threading vs multiprocessing trade-offs
- File I/O operations
- Command-line argument parsing
- Performance measurement and comparison