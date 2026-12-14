# HTTP in Detail — TryHackMe (recap)

Date: 2026-12-14
Module: How the Web Works

## What I learned

**What HTTP is**
- HTTP (HyperText Transfer Protocol) is the protocol browsers use to request and receive web content. **HTTPS** is the encrypted version.
- The client sends a **request**; the server returns a **response**.

**URL structure**
- `scheme :// [user:password@] host [:port] /path [?query] [#fragment]`
- e.g. `http://localhost:8080/board/2`

**HTTP methods**
- **GET** (retrieve), **POST** (send/submit), **PUT** (create/replace), **DELETE** (remove), plus HEAD, OPTIONS, PATCH.

**Status code classes**
- **1xx** informational
- **2xx** success — 200 OK, 201 Created
- **3xx** redirection — 301 (permanent), 302 (temporary)
- **4xx** client error — 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
- **5xx** server error — 500 Internal Server Error, 503 Service Unavailable

**Headers**
- Carry metadata. Request headers: Host, User-Agent, Referer, Cookie, Content-Type. Response headers: Set-Cookie, Content-Type, Content-Length, Server, Location, plus security headers.

**Cookies**
- Small pieces of data the server sets (`Set-Cookie`) and the browser returns on later requests — used for sessions/authentication and state.

## Why it matters (security)
- This is the **core of web application pentesting** — every request I intercept and modify in Burp is HTTP.
- It connects directly to my Kanboard assessment: I read **status codes** (201 Created = the request succeeded, 403 Access Forbidden = a control held, 302 = a redirect), inspected **headers** (Server leak, Set-Cookie flags, security headers like CSP and X-Frame-Options), and modified **request parameters**.
- **Methods** matter for access-control testing (e.g. is DELETE allowed when it shouldn't be?).
- **Cookies = session management**: missing HttpOnly/Secure/SameSite flags, or stealing/forging a session cookie, is a common finding.

## Next
- The web hacking modules (walking an application, content discovery) — directly on the web-pentest path.
