# Using xemoq

xemoq is a small Python tool for date iso lint on CSV files: it reads input, reports what it finds, and exits with a clear status code.


```sh
python -m xemoq input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
