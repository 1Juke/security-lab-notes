# JavaScript: Simple Demo

2026-12-04 · TryHackMe

## What I learned

Basic JavaScript, again mostly a recap of the foundations:

- Variables with `let` and `const` (`const` can't be reassigned); older code uses `var`.
- Types: strings, numbers and booleans, plus arrays and objects for grouped data.
- `console.log()` prints to the browser's developer console.
- Functions group reusable code: `function name(args) { ... }`.
- JavaScript runs in the browser, on the page, so it can read and change what's on screen.

## Why it matters

JavaScript runs in the browser, which means the server sends it to every visitor and anyone can read it. That is not just theory: in the PortSwigger lab "unprotected admin functionality with unpredictable URL" the admin path was sitting in the page's own JavaScript, and reading the source was enough to find it. For a web pentester, reading a site's client-side JavaScript is a routine first step.

## Next

- Keep going with the PortSwigger access control labs and headercheck.
