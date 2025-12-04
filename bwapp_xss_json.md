# bWAPP `xss_json.php` (Medium) – exploit guide

## Scenario overview
`xss_json.php` demonstrates reflected XSS delivered in a JSON response. On "Medium" difficulty the page enforces `Content-Type: application/json` and expects a JSON payload, but it still concatenates user-controlled values into the output without HTML encoding or JSON string escaping. When the JSON is rendered in the DOM (as the challenge page does), the injected value executes.

## How the vulnerability works
- The page reads JSON fields such as `title` and `text` from the POST body.
- These values are reflected into the JSON response, and the challenge page inserts that JSON into the DOM via `innerHTML`.
- Because the values are inserted without encoding, attackers can add tags or event handlers that the browser will execute.

## Exploitation steps
1. In bWAPP, open **XSS – Reflected (JSON)** and set the security level to **Medium**.
2. Capture the request with a proxy (Burp/ZAP) or use `curl`/browser devtools to resend it with a custom JSON body.
3. Keep the header `Content-Type: application/json`; Medium mode rejects other content types.
4. Place an XSS payload in a field that is reflected (e.g., `title`). Submit the request.
5. The response JSON is immediately rendered by the page. If the payload contains executable markup, the alert fires.

## Tested payloads
Send one of these bodies to `/bWAPP/xss_json.php` with the JSON content type:

1) Straight `<script>` tag
```http
{"title":"<script>alert('xss-medium')</script>","text":"test"}
```

2) Attribute-based payload (works if script tags are filtered but quotes are not)
```http
{"title":"\"onmouseover=alert('xss-medium') autofocus x=\"","text":"test"}
```

3) Minimal HTML-breaking payload
```http
{"title":"</title><img src=x onerror=alert('xss-medium')>","text":"test"}
```

## Mitigation notes
- Properly HTML-encode values before injecting them into any HTML context; prefer `textContent`/`innerText` over `innerHTML`.
- Use a JSON serializer that escapes characters like `<`, `>`, `&`, `'`, and `"` when returning JSON that will be embedded in HTML.
- Apply a Content Security Policy (CSP) to reduce script injection impact.
