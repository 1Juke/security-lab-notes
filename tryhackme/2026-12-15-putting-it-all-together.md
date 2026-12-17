# Putting It All Together

**TryHackMe - Pre Security** · How The Web Works

How the separate pieces of the web combine to serve a page - the journey from typing a URL
to seeing the site. A modern website is many components, not just "a server".

## The components of a web request
1. **DNS** - resolves the domain name to the server's IP address.
2. **Request** - the browser opens a connection and sends an HTTP(S) request.
3. **Load balancer** - spreads traffic across multiple back-end servers for reliability
   and scale.
4. **WAF (Web Application Firewall)** - inspects incoming requests and blocks malicious
   ones before they reach the app.
5. **Web server** - the application that processes the request and builds the response.
6. **Database** - stores the site's data; the back end queries it as needed.
7. **CDN (Content Delivery Network)** - caches static content (images, CSS, JS) on servers
   close to the user for speed.

## Flow
URL -> DNS lookup -> (CDN for static assets) -> load balancer -> WAF -> web server ->
database -> response (HTML) -> browser renders the page and fetches further assets.

## Takeaways
- Each component (DNS, WAF, web server, database, CDN) is both a moving part and a
  potential attack surface or defensive control.
- Understanding this stack is what lets you reason about where a web app can be attacked
  or hardened.
