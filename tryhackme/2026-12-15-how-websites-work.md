# How Websites Work

**TryHackMe - Pre Security** · How The Web Works

A website is made of a **front end** (what runs in your browser) and a **back end**
(what runs on the server). When you visit a site, your browser sends an HTTP request and
the server responds with the page, which the browser then renders.

## Front end (client-side)
- **HTML** - the structure and content of the page (headings, text, links, forms).
- **CSS** - the styling (colours, layout, fonts, spacing).
- **JavaScript** - behaviour and interactivity (menus, form validation, dynamic content).
- All of this runs in the browser, so anyone can read it (right-click -> View Source, or
  browser Dev Tools). Nothing in the front end is truly secret.

## Back end (server-side)
- The server code plus the database that the user never sees directly.
- Handles logic, authentication and database access, then returns HTML to the browser.

## Security notes
- Because front-end code is fully visible, developers sometimes leave **sensitive data or
  comments in the HTML/JS** (API keys, hidden admin links, credentials) - a real recon
  target.
- **Dev Tools** let you inspect and temporarily edit the page locally (unhide elements,
  enable a disabled button). This only changes *your* view, not the server - but it is
  useful for testing client-side controls.

## Takeaways
- Front end = HTML/CSS/JS, visible to everyone; back end = hidden server logic.
- Always check the page source and JS - front-end code regularly leaks useful information.
