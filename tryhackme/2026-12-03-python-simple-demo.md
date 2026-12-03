# Python: Simple Demo

2026-12-03 · TryHackMe

## What I learned

Basic Python. Mostly a recap of things I already use, but good to go over the foundations:

- Variables hold values, and you assign with `=`.
- Common types: strings (text), integers (whole numbers) and booleans (true/false).
- `print()` writes to the screen. An f-string, `f"...{value}..."`, drops a variable into text.
- A script runs top to bottom, and you run it with `python file.py`.
- `for` loops repeat over items, and `if` / `else` choose between paths.

## Why it matters

Python is the main language for small security tools and scripts, so these basics are the ground everything else stands on. I'm already building on them in my own tool, headercheck, which sends an HTTP request and reports on the response's security headers.

## Next

- Keep building headercheck: cookie-flag and version-leak checks.
