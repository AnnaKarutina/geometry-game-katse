# Geometry Game

An object-oriented geometry game developed in Python.

## Project description

The application allows users to work with geometric objects,
calculate distances and rectangle areas, and determine whether
a point is located inside a rectangle.

A graphical user interface will be added using Python Turtle.

## Technologies

- Python
- Turtle
- Git
- GitHub
- GitHub Actions
- unittest

## Project setup

Clone the repository:

```bash
git clone git@github.com:AnnaKarutina/geometry-game.git
```

Open the project directory:

```bash
cd geometry-game
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the application

```bash
python main.py
```

## Running tests

The project uses the Python `unittest` framework for automated testing.

Run all tests from the project root directory:

```bash
python -m unittest discover -v
```

Test results:

- `OK` - all tests passed.
- `FAIL` - the actual result does not match the expected result.
- `ERROR` - an error occurred during test execution.

## Continuous Integration (CI)

The project uses GitHub Actions to automatically run tests.

To view the CI results:

1. Open the GitHub repository.
2. Select the **Actions** tab.
3. Open the latest workflow run.
4. Check the test results.

CI verification experiments, results and conclusions are documented in [KONTROLL.md](KONTROLL.md).

## Project status

Under development.

## Author

Anna Karutina