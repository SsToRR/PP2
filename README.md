# Programming Principles 2

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-green)

My Python labs from the Programming Principles 2 course at Kazakh-British Technical University.

## Highlights

- **`Lab8/`: Pygame games:** Snake (`snake.py`), Racer (`racer.py`) and a Paint app (`paint.py`).
- **`Phonebook ProMax/`:** a PostgreSQL phonebook CLI with insert, upsert, CSV bulk import, search, pagination and delete.
- **`Lab1/`–`Lab11/`:** Python fundamentals, data structures, regex, file I/O and more.

## Phonebook setup

Set your PostgreSQL credentials in `Phonebook ProMax/database.ini`, then run:

```bash
pip install psycopg2-binary
cd "Phonebook ProMax" && python main.py
```
