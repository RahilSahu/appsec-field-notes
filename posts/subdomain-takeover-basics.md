# Subdomain takeover basics: the dangling DNS record that hands out your domain

A subdomain takeover happens when a DNS record points at a service
that no longer exists, and someone else claims that service. The
attacker does not hack your server. They just register the thing your
DNS still points to, and your domain starts serving their content.
From a browser's point of view nothing looks wrong: the URL is yours,
the certificate can even be valid, and the page is theirs.

I find these in almost every external assessment where the client has
been around for a few years. Somebody spun up a marketing page, a
staging app, or a support portal on a cloud service, then deleted the
service and forgot the DNS record. The record is the whole bug.

## Step 1: list the subdomains and their DNS

Start with the subdomain list, from certificate transparency logs,
brute forcing with a wordlist, or the client's own asset inventory if
they have one. For each subdomain, resolve its DNS:

```bash
dig old-blog.example.com
dig staging.example.com CNAME
```

You are looking for records that point somewhere else: a CNAME to a
cloud provider, an A record to an IP that answers nothing, or an NS
record delegating to nameservers that no longer exist. A CNAME like
`old-blog.example.com` pointing to `example.github.io` or
`example.herokuapp.com` is the classic shape. The question to ask of
every such record is simple: does the thing it points to still belong
to us?

## Step 2: check whether the destination is claimable

A dangling CNAME is only exploitable if the service on the other end
lets anyone claim that name. Some examples from real engagements:

- **GitHub Pages, Heroku, Azure, AWS S3, and similar platforms.**
  If the project, app, or bucket behind the name was deleted, the
  name is free again. Registering it is a normal signup flow, and
  the platform will happily serve your content under the victim's
  subdomain.
- **Shopify, Tumblr, and other hosted services.** Same pattern: the
  store or blog was deleted, the custom domain mapping was never
  removed, and the subdomain can be re-attached by a new account.
- **A records pointing at dead IPs.** Harder to exploit, since you
  cannot usually claim a specific cloud IP, but elastic IPs do get
  recycled, and a forgotten A record to a released IP is worth
  checking rather than assuming.

Verify before you report. If you can, claim the resource in a test
account, serve a harmless proof page, screenshot it, and then release
the resource immediately. Never serve phishing content or collect
credentials, even to prove a point.

## Step 3: work out the real impact

Severity depends on what the subdomain can do. A bare marketing page
is a reputation and phishing problem: the attacker can serve a
convincing login page on your domain and harvest credentials, or host
malware and get your domain flagged. That is already serious.

It gets worse when the subdomain shares cookies or trust with the
main application. If the parent domain sets a cookie without the
`__Host-` prefix, a takeover of any subdomain can set cookies for the
whole domain, which is a route to session fixation. If the subdomain
is in the Content Security Policy of the main site, attacker
JavaScript on it can run in the main site's context. Check both
before you write the severity, because they move the finding from
medium to high.

## How to fix it, in order

1. **Delete the DNS record.** If the service is gone, the record
   should be gone too. This is the fix, and it takes a minute.
2. **Reclaim the resource if the service still exists.** If the app
   is still live somewhere, re-attach the subdomain to the right
   account and remove the dangling mapping.
3. **Audit all subdomains, not just the one you found.** One
   dangling record means the process is broken. Pull the full list
   from the DNS zone and check every CNAME and A record the same
   way. I usually find two or three more in the same assessment.
4. **Add it to the decommissioning checklist.** Every time a cloud
   resource is deleted, the DNS record goes with it. Automate the
   check: a weekly job that resolves every CNAME and flags any that
   point at an unclaimed or nonexistent destination costs almost
   nothing and catches this class of bug permanently.

## What good looks like

The cheapest defence is a habit, not a product. Keep an inventory of
every subdomain and what it points to, and make DNS cleanup part of
teardown instead of an afterthought. Attackers scan for dangling
records constantly, because the payoff is a trusted domain with zero
exploitation effort. The fix is deleting one line in a zone file.
