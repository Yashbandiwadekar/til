# TLS 1.3 Says It's TLS 1.2

**What:** In a packet capture, a TLS 1.3 connection carries the version `0x0303` in its record
header, which is the code for **TLS 1.2**. The real version is in an extension called
`supported_versions`.

**Why it matters:** Any tool that reads the obvious version field will label every TLS 1.3
session as TLS 1.2. An audit report built on that is simply wrong.

## Details

Some middleboxes (firewalls, proxies) dropped connections with a version number they didn't
recognise. So TLS 1.3 froze the old fields at a familiar value and moved the real negotiation
into an extension that old devices ignore.

| Field | TLS 1.2 session | TLS 1.3 session |
|---|---|---|
| Record header version | `0x0303` | `0x0303` |
| ServerHello legacy version | `0x0303` | `0x0303` |
| ServerHello `supported_versions` | absent | **`0x0304`** |

The first ClientHello record may also say `0x0301`, again for compatibility.

**How to tell properly:**
1. Read `supported_versions` in the **ServerHello**. The ClientHello only lists what the client
   *offers*.
2. As a cross-check, look at the chosen cipher. `0x1301` to `0x1305` exist only in TLS 1.3.

```bash
tshark -r capture.pcap -Y "tls.handshake.type == 2" \
  -T fields -e tls.handshake.extensions.supported_version -e tls.handshake.ciphersuite
```

The cipher is how the bug showed up in our project: a session labelled "TLS 1.2" had negotiated
`0x1302`, which TLS 1.2 doesn't have.

**Related:** in TLS 1.3 the server's certificate is **encrypted**. A passive capture shows no
certificate, so report "not visible", not "no certificate".

## Source

SecureMailScope, a team project that analyses mail-server TLS from PCAPs, and RFC 8446
(sections 4.1.3, 4.2.1 and 5.1).
