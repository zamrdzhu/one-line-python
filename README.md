# One Line of Python — This Month, With Today Highlighted

[![make.fun · u-mfnakmal-best-one-line-of-python-04eb5875](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/zamrdzhu/one-line-python/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)
[![reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/zamrdzhu/one-line-python/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-best-one-line-of-python-04eb5875)

One line of Python that prints the current month's calendar — with today wrapped in brackets — built entirely from the standard library.

## The line

```python
print((lambda d:'\n'.join([f'{d:%B %Y}'.center(20),'Mo Tu We Th Fr Sa Su']+[' '.join(f'[{x}]' if x==d.day else f'{x:2}' if x else '  ' for x in w) for w in __import__('calendar').monthcalendar(d.year,d.month)]))(__import__('datetime').date.today()))
```

## What it prints

```
   December 2026
Mo Tu We Th Fr Sa Su
    1  2  3  4  5 [6]
 7  8  9 10 11 12 13
14 15 16 17 18 19 20
21 22 23 24 25 26 27
28 29 30 31
```

## Why it is surprising

- **No imports, no statements, one expression.** A `lambda` takes today's date once, so the line never repeats itself, and `__import__` pulls in `calendar` and `datetime` inline.
- **It rebuilds the calendar by hand.** Instead of calling `calendar.month()`, it takes the raw week grid from `monthcalendar()` and formats every cell itself: days outside the month become blanks, ordinary days are right-aligned in two columns, and today — and only today — gets brackets.
- **It does a real job.** `cal` in one line: the answer to "what day is the 15th?" without leaving the terminal, and it is correct on every day of the month, including the 1st and the 20th–31st (a naive `str.replace` on `calendar.month()` would corrupt the year header on those days).

## Run it

```sh
python3 main.py   # writes the one-liner to /output/entry.txt
```

Standard library only — no network, no installs, deterministic output.
The entry judged by make.fun is the one line `main.py` writes to
`/output/entry.txt` (249 characters, well inside the 500-character gate).

## License

MIT — see [LICENSE](LICENSE).
