# Access control

PortSwigger Web Security Academy · started 2026-12-02

Notes from the access control labs, one section per lab. No exact solutions, only how each flaw works and how to fix it.

| Lab | Level | Done |
|---|---|---|
| Unprotected admin functionality | Apprentice | 2026-12-02 |
| Unprotected admin functionality with unpredictable URL | Apprentice | 2026-12-02 |
| User role controlled by a request parameter | Apprentice | 2026-12-02 |
| User role can be modified in user profile | Apprentice | 2026-12-03 |
| User ID controlled by request parameter | Apprentice | 2026-12-08 |
| User ID controlled by request parameter, with unpredictable user IDs | Apprentice | 2026-12-08 |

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

## Unprotected admin functionality with unpredictable URL

2026-12-02 · Apprentice · vertical privilege escalation

### What I learned

- A random-looking path is harder to guess than `/admin`, but it is not secret if it appears in the page's own code.
- The browser downloads all of a page's JavaScript. If the code names the admin path, I can read it in the source, even when the path sits inside an `if (isAdmin)` block that doesn't run for me. The check hides the link, not the path.
- View source (Ctrl+U) shows the raw HTML and inline JavaScript the server sent.

### How I found it

1. A common admin path gave `Not Found`, and `robots.txt` didn't help this time.
2. Viewed the page source and read the inline JavaScript.
3. A script set the admin panel's path in a variable, guarded by an `isAdmin` check. The guard only decides whether to show the link.
4. Opened that path directly. No login and no admin role, and the panel still loaded.

### Vulnerability

**What the flaw was:** the admin panel had no server-side access check. It was only "hidden" by a random URL and a client-side `isAdmin` flag.

**Why it happened:** the access decision was left to client-side JavaScript, which the user's browser downloads and the attacker fully controls and reads. The random path is security through obscurity, and it leaked in the script sent to every visitor.

**How to fix it:**

- Decide access on the server, on every admin request. Deny by default and answer `403 Forbidden`.
- Never rely on client-side JavaScript or a secret URL for access control. Both are visible to the user.

## User role controlled by a request parameter

2026-12-02 · Apprentice · vertical privilege escalation · first lab solved with Burp Suite

### What I learned

- Burp Suite is an intercepting proxy. It sits between the browser and the server, so a request can be paused, changed and forwarded. An intercepted request has the same shape I used in headercheck: a method and path, then headers.
- Some sites decide a user's role from a value the browser sends, such as a cookie. The browser fully controls what it sends, so the user controls that value.
- Here the request carried `Cookie: Admin=false`. Changing it to `Admin=true` made the server treat me as an administrator.

### How I found it

1. Logged in as a normal user and intercepted a request in Burp.
2. Saw `Admin=false` in the `Cookie` header.
3. Requested `/admin` with the cookie changed to `Admin=true`. The admin panel loaded.
4. The delete action checks the same cookie, so I changed `Admin=false` to `Admin=true` on that request too, and the user was deleted.

### Vulnerability

**What the flaw was:** the server decided admin rights from a cookie the client sends. Any user could set `Admin=true` and gain admin access.

**Why it happened:** an access decision was based on client-controlled input instead of trusted server-side state. Anything the browser sends (cookies, parameters, headers) can be changed by the user.

**How to fix it:**

- Derive the role from server-side session data tied to the account, never from a value the client can set.
- Check the role on the server for every admin action, and deny by default.

## User role can be modified in user profile

2026-12-03 · Apprentice · vertical privilege escalation · Burp Repeater

### What I learned

- Burp Repeater takes one request and lets me edit and resend it freely, without going through the browser. Good for trying different values on the same request.
- A profile-update request can carry more than it shows. Updating my email sent only an email field, but the response returned the whole user object, including `"roleid":1`.
- Adding `"roleid":2` to the request body made the server change my role to admin. It trusted a field the user should never control.

### How I found it

1. Logged in, changed my email on the account page, and sent that request (`POST /my-account/change-email`) to Burp Repeater.
2. The response returned my user object, including `"roleid":1`.
3. Added `"roleid":2` to the JSON body and resent. The response showed `"roleid":2`.
4. The role change saved to my account, so the admin panel opened in the browser and I deleted the user.

### Vulnerability

**What the flaw was:** the profile-update endpoint accepted a `roleid` field and used it to set the user's role. A normal user could make themselves an administrator.

**Why it happened:** the server bound every field in the request body to the account, including one that decides privilege. This is mass assignment: trusting client input for fields that should be server-controlled.

**How to fix it:**

- Accept only the fields a user is allowed to change, here the email. Ignore anything else in the body.
- Keep privilege fields like `roleid` server-side, changeable only through a separate, authorised admin action.

## User ID controlled by request parameter

2026-12-08 · Apprentice · horizontal privilege escalation (IDOR)

### What I learned

- Horizontal privilege escalation: reaching another user's data at the same level, not climbing to a higher role.
- The account page identified the user by an `id` parameter in the URL, like `/my-account?id=wiener`. Changing it to another username returned that user's account page, including their API key.
- This is an IDOR (insecure direct object reference): the app uses a user-supplied identifier to fetch a record, without checking the caller is allowed to see it.

### How I found it

1. Logged in and opened the account page. The URL contained `?id=wiener`.
2. Changed the id to another username. The page returned that user's details, including their API key.

### Vulnerability

**What the flaw was:** the account page returned whichever user's data matched the `id` parameter, with no check that the logged-in user owned that account.

**Why it happened:** the app trusted a user-controlled identifier to decide whose data to show, and skipped the ownership check. Simple to exploit, and very common in the real world.

**How to fix it:**

- On every request, check that the logged-in user is allowed to access the requested record. Don't rely on the identifier alone.
- Prefer identifiers tied to the session over ones passed in the request, or verify ownership server-side before returning any data.

## User ID controlled by request parameter, with unpredictable user IDs

2026-12-08 · Apprentice · horizontal privilege escalation (IDOR)

### What I learned

- Same IDOR as before, but users are identified by a GUID (a long random ID) instead of a username, so the id can't just be guessed.
- Unpredictable is not the same as secret. The app disclosed carlos's GUID elsewhere, on the blog where posts link to their author, so it could be harvested and reused.
- Making an identifier hard to guess is not an access control. It only slows down an attacker who first has to find the id.

### How I found it

1. Found a blog post by carlos and followed the author link. The URL revealed his GUID.
2. Put that GUID into the account page's `id` parameter and got carlos's account, including his API key.

### Vulnerability

**What the flaw was:** the account page returned any user's data by `id`, with no ownership check. The GUID only made the id harder to guess, not protected.

**Why it happened:** the app relied on the identifier being unpredictable instead of checking authorisation, and then leaked that identifier elsewhere on the site.

**How to fix it:**

- Check on the server, on every request, that the logged-in user owns the requested record.
- Don't treat an unguessable identifier as a security measure.

## Next

- User ID controlled by request parameter with data leakage in redirect
- Insecure direct object references (IDOR on a file or resource)
- Then Practitioner labs (URL-based, method-based access control)
