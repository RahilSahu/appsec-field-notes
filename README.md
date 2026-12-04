# AppSec Field Notes

Short, practical security notes written from real assessment work.
No theory for its own sake: every post explains what the issue is,
how to test for it, and how to fix it, with commands you can run.

Written by Rahil Sahu, Penetration Tester and Application Security
Engineer. The companion tools live in my other repositories and are
linked from each post.

## Posts

| Post | What it covers |
| --- | --- |
| [HTTP security headers, explained honestly](posts/http-security-headers.md) | Which headers actually matter, which are theatre, and how to check a site in one command |
| [File upload security: the testing checklist I actually use](posts/file-upload-security-checklist.md) | Extension, magic bytes, polyglots, path traversal, and the checks most upload handlers miss |
| [JWT security: how to audit a token by hand](posts/jwt-security-audit.md) | alg none, weak HMAC secrets, expiry and claim mistakes, decoded step by step |
| [SPF, DMARC and DKIM: why spoofing your domain is probably trivial](posts/email-auth-spf-dmarc-dkim.md) | The three records that stop email spoofing, and why p=none means you have not started |
| [The RLO filename trick: when a PDF is not a PDF](posts/rlo-filename-spoofing.md) | Right-to-Left Override filename spoofing, how it renders, and how to detect it |
| [Subdomain takeover basics: the dangling DNS record that hands out your domain](posts/subdomain-takeover-basics.md) | How dangling CNAMEs get claimed, how to verify one safely, and the one-line fix |
| [SSRF testing checklist: how to test a URL fetcher without setting anything on fire](posts/ssrf-testing-checklist.md) | Finding URL fetchers, proving the fetch, probing internal addresses, and the parser tricks that defeat blocklists |
| [IDOR testing method: finding broken access control without touching other people's data](posts/idor-testing-method.md) | The two-account method for broken object level authorisation: replaying your own object ids as another user, and what actually counts as proof |
| [Inside a fake-cheat stealer campaign: how lure repos deliver malware](posts/fake-cheat-stealer-campaign.md) | Anatomy of real lure repositories: fake release links, decoy source, password-protected archives, redirector kits, and the four-group checklist for grading them without running anything |
| [API rate limiting and abuse: how to test whether a limit actually stops anyone](posts/api-rate-limiting-and-abuse.md) | Finding the endpoints that hurt, sending a controlled burst, testing how the limit counts, and what a good fix looks like |
| [Password storage with modern hashing: what I actually check in a review](posts/password-storage-modern-hashing.md) | Argon2id, bcrypt, or scrypt, unique salts, the pepper question, and how to verify a hash when the database leaks |

## How each post is written

Every post follows the same pattern, because that is the pattern a
finding has to survive in a real report:

1. What the issue is, in plain language, with the standard it maps to
   where one exists (for example OWASP API Security Top 10 for broken
   object level authorisation).
2. How to test for it, step by step, with the exact commands or
   requests to send.
3. What actually counts as proof, and what does not.
4. How to fix it, written for the developer who has to do the work.
5. Where relevant, how the finding is worded in an assessment report.

The testing methods stay inside authorised scope by design: the IDOR
post uses two accounts you own, the SSRF post proves the fetch before
probing anything internal, and no post needs another user's real data
to make its point.

## Project structure

```text
posts/    one Markdown file per post, named after its topic
README.md this index, with the post list kept in the table above
```

There is no build step and nothing to install: the posts are plain
Markdown and read directly on GitHub.

## Author

Rahil Sahu, Penetration Tester and Application Security Engineer.

- GitHub: [@RahilSahu](https://github.com/RahilSahu)
- Portfolio: https://rahilsahu-portfolio.netlify.app

## Why these exist

Interviewers and clients both ask the same thing in different words:
can this person explain a security issue clearly, to someone who has
to fix it? These notes are my answer, written the way I write findings
in assessment reports.

## Contributing

Corrections are welcome, especially where a post is wrong or out of
date. Open an issue or a pull request with evidence: a spec link, a
tool output, or a test case. Claims without evidence will be asked for
evidence, the same standard I hold my own posts to.

## License

Posts are shared under CC BY 4.0: reuse them with credit. Code samples
in the posts are MIT.
