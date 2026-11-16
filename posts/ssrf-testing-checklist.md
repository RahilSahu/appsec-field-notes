# SSRF testing checklist: how to test a URL fetcher without setting anything on fire

Server-side request forgery is the bug where the server fetches a URL
you choose, on your behalf, from inside its own network. You hand it
a web address, and it makes the request from a place that can reach
internal services, cloud metadata, and admin panels that no outside
user should ever touch. The fix is boring and well understood, which
is why I still find this bug in apps that fetch user-supplied URLs:
somebody added a feature and nobody asked where the request comes
from.

This is the checklist I run on any feature that takes a URL.

## 1. Find every place the app fetches a URL

SSRF hides in features that sound harmless. Webhook URLs, import from
URL, fetch image from URL, generate PDF from a link, link previews,
avatar from URL, RSS readers, and any API parameter named url, link,
fetch, or import. I grep the API docs and the UI for anything that
takes a web address, then test each one separately, because one
endpoint may be locked down while another was forgotten.

## 2. Confirm the server actually fetches it

Before testing anything internal, prove the fetch happens. Point the
feature at a server you control, or at Burp Collaborator or
interactsh, and watch for the incoming request. A DNS lookup alone
does not prove a fetch: some apps only resolve the hostname to
validate it. You want to see a full HTTP request arrive, with the
server's user agent and source IP. If nothing arrives, try a plain
public URL first, then an HTTP URL instead of HTTPS, since some
fetchers only speak one.

## 3. Walk the internal network, carefully

Once a fetch is confirmed, test the addresses that matter, always
against a target you are authorised to test:

- **Cloud metadata:** `http://169.254.169.254/latest/meta-data/` on
  AWS, and the equivalent metadata endpoints on GCP and Azure. A
  response here is usually the highest severity finding in the whole
  assessment, because metadata can hand out temporary credentials.
- **Loopback:** `http://127.0.0.1/`, `http://localhost/`, and
  `http://[::1]/`, plus common local ports such as 6379 (Redis),
  9200 (Elasticsearch), and 8080 or 8443 (internal admin panels).
- **Private ranges:** `10.0.0.0/8`, `172.16.0.0/12`, and
  `192.168.0.0/16`. Scan a small set of likely hosts, not the whole
  range, and record response times: a fast connection refused and a
  slow timeout tell you different things.

Never run this against infrastructure you do not have permission to
test. Hitting a production metadata endpoint with a crafted request
is real traffic, and a scan that looks like reconnaissance will be
treated as one.

## 4. Test the parser, because the parser is the bug

Most SSRF defences are a blocklist checked against the URL as
written, and URL parsers disagree about what a URL means:

- **Redirects:** point the fetcher at a public URL that 302s to
  `http://169.254.169.254/`. If the fetcher follows redirects without
  re-checking the destination, the blocklist never sees the real
  target.
- **The @ trick:** `http://public.com@127.0.0.1/` treats everything
  before the @ as a username. Some validators read the first host,
  some read the last.
- **Odd encodings of localhost:** `http://0x7f.0.0.1/`,
  `http://2130706433/` (decimal), `http://0177.0.0.1/` (octal), and
  `http://127.1/`. All of these mean 127.0.0.1 to a resolver, and
  many blocklists only match the dotted form.
- **DNS rebinding:** a hostname that resolves to a public IP the
  first time and a private IP the second defeats check-then-fetch
  validation. The fix is to resolve once and connect to that
  address, not to resolve twice.

## 5. Work out what the response leaks

SSRF severity depends on what comes back. Full read SSRF, where the
fetched content is returned to you, is the worst case: you can read
internal pages directly. Blind SSRF, where you only get a status
code or a timing difference, is still a real finding, because it
lets you map the internal network and, on cloud metadata, often
exfiltrate credentials through a URL parameter the fetcher will
follow. Record which of the two you have before you write the
severity.

## How to fix it

1. **Allowlist, not blocklist.** Only fetch from hosts the feature
   actually needs, and reject everything else, including private
   and loopback addresses.
2. **Resolve once, connect to the result.** Validate the resolved
   IP, not the hostname string, and never follow a redirect to a
   private address.3. **Block cloud metadata explicitly.** `169.254.169.254` and the
   GCP and Azure metadata hosts should be unreachable from the
   application tier at the network level, not just in code.
4. **Give the fetcher no ambient credentials.** The service that
   fetches user URLs should run with a bare identity: no cloud
   role, no internal network access, and a short timeout.

A URL fetcher is a proxy you give to strangers. Test it like one.
