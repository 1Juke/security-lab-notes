# Access control

PortSwigger Web Security Academy · started 2026-12-02

Notes from the access control labs, one section per lab. No exact solutions, only how each flaw works and how to fix it.

| Lab | Level | Done |
|---|---|---|
| Unprotected admin functionality | Apprentice | 2026-12-02 |

## Key ideas

- **Access control** decides whether a user may do something. It builds on authentication (who you are) and session management (which requests are yours).
- **Vertical privilege escalation:** a normal user reaches functions meant for a higher role, such as an admin panel.
- **Horizontal privilege escalation:** a user reaches another user's data at the same level.
- Hiding a URL is not access control. The server has to check every request.

## Unprotected admin functionality

2026-12-02 · Apprentice · vertical privilege escalation

### What I learned

- `robots.txt` is a public file that asks search engines not to index certain paths. Anyone can read it, so it can reveal paths the developer wanted to keep out of sight.
- `Not Found` on a common path like `/admin` doesn't mean there is no admin panel. It can sit at a less obvious path.
- When access control is missing, knowing the URL is enough. No login needed.

### How I found it

1. Tried a common admin path. The server answered `Not Found`.
2. Read `robots.txt`. Its `Disallow` line listed the path of the admin panel.
3. Opened that path without logging in. The admin panel loaded and let me delete a user.

### Vulnerability

**What the flaw was:** the admin panel had no server-side access check. Anyone who knew the URL could use admin functions, such as deleting users.

**Why it happened:** the developer relied on the URL staying hidden (security through obscurity), then listed it in `robots.txt` to keep it out of search engines, which disclosed it to everyone.

**How to fix it:**

- Check on the server, on every request to an admin function, that the user is logged in and has the admin role. Deny by default and answer `403 Forbidden` otherwise.
- Enforce the check in one central place, so a new admin page can't be added without it.
- Don't use `robots.txt` to hide anything. It is public, and a page behind a login can't be indexed anyway.

## Next

- Unprotected admin functionality with unpredictable URL
- Set up Burp Suite Community for the labs that need intercepted requests
