# Interview Prep 2026

A Python project for practicing LeetCode questions.

## Project Structure

```
interviewprep2026/
├── leetcode/          # LeetCode solutions organized by topic
├── tests/             # Unit tests for solutions
├── pyproject.toml     # Project configuration
└── README.md          # This file
```

## Setup

1. Create a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install the project in editable mode:
   ```bash
   pip install -e .
   ```

3. Install development dependencies (optional):
   ```bash
   pip install -e ".[dev]"
   ```

## Usage

Add your LeetCode solutions in the `leetcode/` directory, organized by topic or problem number.

## Running Tests

```bash
pytest
```

## Code Formatting

```bash
black leetcode/ tests/
```

