# Biology Revision App

A spaced-repetition revision tool for **GCSE Edexcel Biology (1BI0)**, written in Python for the COM5013 Algorithms and Data Structures coursework (CW1) at Buckinghamshire New University.

You answer a flashcard, mark yourself right or wrong, and the app decides when to show that card again. Cards you know come back less often; cards you get wrong come back quickly. The app has a command-line interface and a small Flask web interface that share the same code.

## Features

- Add, list, search and delete flashcards (topic, subtopic, question, answer, difficulty 1 to 3)
- Prefix and keyword search (for example `mito` finds mitochondria cards)
- "Did you mean...?" suggestions when a search finds nothing (for example `mitocondria` suggests `mitochondria`)
- Five ways to sort the card list, including by question, topic, difficulty and wait time
- Import cards from a CSV file (duplicates and bad rows are skipped and reported)
- Spaced-repetition revision: a correct answer doubles the card's interval (up to 30 days); a wrong answer resets it to 60 seconds
- Undo the previous answer during revision (press `u`)
- Saves to `deck.json`, so your progress is kept between sessions

## Data structures and algorithms

| Feature | Data structure / algorithm | Why |
|---|---|---|
| Card storage and lookup by ID | Hash map (`dict`) | O(1) average add, get and delete |
| CSV duplicate detection | Hash set | O(1) average membership check |
| Search by prefix or keyword | Trie | Cost depends on the prefix length, not on the number of cards |
| "Which card is due next?" | Min-heap (priority queue) with lazy deletion | O(log n) scheduling |
| Undo previous answer | Stack | O(1) push and pop, last in first out |
| "Did you mean...?" suggestions | Dynamic programming (edit distance) | O(m × n) table; two rows kept at once, so O(n) memory |
| Sorting the card list | Bubble, merge (used by the CLI), quick and counting sort | Compared in the benchmarks |

Time-complexity results from the benchmarks are in the coursework report.

## Requirements

- Python 3.11 or newer
- `pytest` (for the tests)
- `flask` (only for the web interface)

```
pip install pytest flask
```

## Running the app

Run all commands from the project's top-level folder.

**Command line**

```
python -m src.cli
```

Menu: 1 Add, 2 List, 3 Search, 4 Delete, 5 Import from CSV, 6 Revise, 7 Quit.

**Web interface**

```
python run_web.py
```

Then open <http://127.0.0.1:5000> in a browser. Press `Ctrl+C` in the terminal to stop it. The web app is a single-user local app with no login, so only run it on your own computer.

## Loading the full card set

The file `biology_cards_full.csv` contains 612 cards covering all nine Edexcel topics.

- CLI: choose option **5** and enter the path to the file.
- Web: open the **Import** page and upload the file.

CSV columns (all required): `topic, subtopic, question, answer, difficulty`.
Difficulty: 1 = recall, 2 = explain or apply, 3 = higher-tier or calculation.

## Running the tests

```
python -m pytest
```

To see each test by name:

```
python -m pytest -v
```

See `TESTING.md` for what each test file covers.

## Running the benchmarks

```
python -m benchmarks.benchmark_sorts
python -m benchmarks.benchmark_search
python -m benchmarks.benchmark_scheduler
python -m benchmarks.benchmark_deck
python -m benchmarks.benchmark_optimisations
python -m benchmarks.benchmark_spellcheck
```

Add `--quick` for a fast check or `--large` for bigger input sizes (slow, uses a lot of memory). Each script prints its tables and saves them in `benchmarks/results/`.

## Project layout

```
src/            core code (card, deck, storage, importer, trie index, heap, scheduler, sorter, undo stack, spellcheck, CLI)
web/            Flask interface (app.py, templates/, static/)
tests/          pytest tests
benchmarks/     timing scripts
run_web.py      starts the web interface
biology_cards_full.csv   612 revision cards
DESIGN.md       design decisions and data-structure choices
TESTING.md      test plan and results
```

## Design notes

- The CLI saves once per revision session; the web interface saves after every answer.
- If the save file is damaged, the app stops with a message instead of overwriting it.
- Sorting uses merge sort in the CLI because it is stable and O(n log n). Quick sort is unstable and counting sort only works on small integer keys, so both are included for comparison in the benchmarks.

See `DESIGN.md` for the full reasoning.

## Author

Hakil Rashid COM5013 Algorithms and Data Structures · Buckinghamshire New University
