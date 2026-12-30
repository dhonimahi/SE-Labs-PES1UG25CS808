# Software Engineering Labs (PES1UG25CS808)

A consolidated portfolio of **Software Engineering (SE) Lab Assignments 1–7** covering requirements engineering, UML and component modeling, interactive Python/Pygame development, static code analysis, code/branch coverage testing, and property-based fuzz testing.

> **Student / SRN:** Bhuvan Raj H (`PES1UG25CS808`) · Section B · Semester 5

## Labs Index

| Lab | Topic | Key Technologies & Deliverables |
| :---: | :--- | :--- |
| **[Lab 1](Lab1/)** | **Requirements Engineering & UML** — Community Lost & Found Matching Network | Requirements table, Use-Case Flow Specification, UML diagrams, final report (`.docx` / `.pdf`) |
| **[Lab 2](Lab2/)** | **Software Design / Lab 2 Report** | Complete documentation (`.docx` / `.pdf`) |
| **[Lab 3](Lab3/)** | **Component Modeling** | Component diagram (`.png`), modeling report & design justification (`.pdf`) |
| **[Lab 4](Lab4/)** | **Word Scramble Repair Lab** *(Vibe Coding)* | Interactive anagram puzzle built with **Python + Pygame** (`main.py`, `game/game_engine.py`, `game/text_box.py`) |
| **[Lab 5](Lab5/)** | **Static Code Analysis** — Retail POS & Discount Tracker | Before/after fixes with **Bandit**, **Flake8**, and **Pylint** reports (`pos_system.py`, `ISSUES_AND_FIXES.md`, `reflection.md`) |
| **[Lab 6](Lab6/)** | **Code & Branch Coverage Testing** — Car Rental Rate | Unit tests (`pytest`) with statement & branch coverage verification and screenshots |
| **[Lab 7](Lab7/)** | **Fuzz Testing with Hypothesis** | Property-based fuzz testing (`processor.py`, `test_processor.py`), failure reproduction & fix report (`.pdf`) |

## Running Code Labs Locally

```bash
# Lab 4 — Word Scramble (Pygame)
pip install pygame
python Lab4/main.py

# Lab 5 — Static Analysis
pip install bandit flake8 pylint
bandit -r Lab5/pos_system.py && flake8 Lab5/pos_system.py && pylint Lab5/pos_system.py

# Lab 6 — Code & Branch Coverage
pip install pytest pytest-cov
pytest Lab6/

# Lab 7 — Hypothesis Fuzz Testing
pip install pytest hypothesis
pytest Lab7/
```

## License

MIT License — see [LICENSE](LICENSE).
