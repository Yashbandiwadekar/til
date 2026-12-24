# "Only Localhost Can Call This" Breaks Behind a Tunnel

**What:** A common shortcut is to protect admin endpoints by checking that the request comes from
`127.0.0.1`. Put a reverse proxy or a tunnel such as `cloudflared` on the same machine, and **every
visitor on the internet** arrives from `127.0.0.1`.

**Why it matters:** The check still runs and still passes. Nothing in the code changed. Only the
deployment did, and that quietly made a local-only control public.

## Details

```
direct:   browser ----------------------> app        peer = browser's IP
tunnel:   browser -> Cloudflare -> cloudflared -> app    peer = 127.0.0.1
                                   (same machine)
```

I had this in a web app whose live-control endpoints were meant for the machine itself. The fix was
to treat any sign of a proxy as "not local":

```python
PROXY_HEADERS = ("cf-connecting-ip", "cf-ray", "x-forwarded-for", "x-real-ip", "forwarded")

def require_local(request):
    if request.client.host not in LOOPBACK:
        raise HTTPException(403)
    if any(h in request.headers for h in PROXY_HEADERS):
        raise HTTPException(403)       # came through a proxy, so not local
```

**The direction matters.** Using these headers to *deny* is safe, because forging one only locks you
out. Using `X-Forwarded-For` to *allow* is not, because a client can send any value it likes.

**What's still weak:** this depends on the proxy adding a header. `cloudflared` does, but a bare TCP
forward wouldn't. Stronger options:
- Require a real login or token on admin endpoints, wherever the request comes from.
- Serve them on a **separate port** or Unix socket that the tunnel doesn't forward.
- Block the path at the proxy as well.

The same trap applies to IP allowlists, per-IP rate limits (everyone shares one bucket) and debug
pages that switch on for localhost.

## Source

Putting my network attack forecasting dashboard behind a Cloudflare Tunnel. Fixed, with a test that
sends the proxy headers and expects a refusal.
