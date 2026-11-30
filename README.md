# proxy-examples

Minimal, copy-paste examples for using **residential / datacenter proxies** with Python, Playwright and Puppeteer — including session stickiness, retry policy and traffic-saving tricks.

Maintained alongside [IPLight](https://www.iplight.net) (dynamic residential from $1.20/GB, static ISP from $3/IP/mo), but everything here is vendor-neutral: you only change the gateway host and username format.

## What's inside

| File | What it shows |
|---|---|
| `python_requests.py` | Session reuse, proxy auth with URL-encoded credentials, retry split by status code |
| `playwright_proxy.py` | Launch-level proxy auth, timezone/locale alignment, `navigator.webdriver` note |
| `puppeteer_proxy.js` | Node equivalent with page-level request blocking |
| `sticky_sessions.py` | Pinning one exit IP per task via session suffix in the username |
| `adaptive_concurrency.py` | Concurrency that shrinks when success rate drops |

## Quick start

```bash
export PROXY_HOST=gateway.example.com
export PROXY_PORT=8000
export PROXY_USER=your-user
export PROXY_PASS=your-pass
python python_requests.py https://httpbin.org/ip
```

## The four mistakes that cost the most

1. **Unencoded credentials.** A password containing `@`, `:`, `#` or `/` must be URL-encoded, or auth silently fails with `407`.
2. **No session pinning.** Dynamic pools rotate IPs per request. Login flows break unless you pin a session ID.
3. **Reusing browser contexts.** Cookies leak between tasks and every task looks compromised. One context per task.
4. **Retrying 403 blindly.** A 403 is usually a bot check, not a proxy failure. Detect the challenge page before you spend more traffic.

## Cost control

Billed per GB? Block what you don't need:

```python
ctx.route("**/*", lambda r: r.abort()
          if r.request.resource_type in ("image", "font", "media")
          else r.continue_())
```

This routinely cuts traffic by 40–70% on content-heavy pages.

## Legal

These examples are for collecting publicly available data and for testing your own endpoints. Respect `robots.txt`, rate limits and the target site's terms of service. Do not use them to bypass access controls, scrape personal data, or commit fraud.

## License

MIT

---

## Article archive (GitHub Pages)

Four long-form posts from the same series are mirrored as static pages under `docs/`,
published at <https://luke22915-debug.github.io/iplight-proxy-guide/>.
Every page points its `canonical` back to the original on dev.to, and the series is listed at
<https://dev.to/iplight/series/47563>. The mirror holds no unique content — it exists so the
series can be linked from places where dev.to links are filtered.
