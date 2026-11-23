# API rate limiting and abuse: how to test whether a limit actually stops anyone

Rate limiting is the control everyone claims to have and almost nobody tests. A limit that only exists in a slide deck is worse than no limit at all: the team stops worrying while an attacker sends ten thousand requests a minute. This note is the test I run when I want to know whether an API's limits work in practice.

## 1. Find the endpoints that hurt when abused

Not every endpoint needs a limit, but some cost real money or real damage when hammered. Login and password reset, because of credential stuffing and lockout abuse. Signup and email verification, because of fake accounts and SMS or email bombing. Search and export, because of scraping and database load. Anything that triggers a third-party call, a file generation, or a message send, because the attacker spends your budget. I list those endpoints first and test them before anything else.

## 2. Learn what the limit claims to be

Before sending a single burst, read the API docs and the response headers. Good APIs tell you the limit: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, or a Retry-After header after a 429. If the docs say 100 requests per minute per IP, that is my test plan. If the docs say nothing and the headers say nothing, I assume the limit does not exist and test to prove it. Silence from the docs is a finding in itself.

## 3. Send a controlled burst, not a flood

Testing a limit is not a denial of service test. I send a modest burst from a single IP, just past the stated limit, and watch the responses. Twenty requests over a limit of ten per minute is enough to learn whether enforcement exists. I use a test account and stop as soon as the behaviour is clear. If the 11th request returns 429, the limit works at that layer. If all twenty return 200, the limit is decoration. Never run this against production without written scope, and never use a distributed burst in a normal assessment: that is load testing, not a security test, and it needs separate permission.

## 4. Test how the limit counts

A limit that counts the wrong thing is easy to walk around, and this is where most real findings live. Send the same burst with a different X-Forwarded-For header on each request: if the limit is keyed to that header, you can reset it at will. Try a second account, a logged-out session, and a different API key, because per-account limits that ignore the IP let one attacker rotate accounts forever. Try the same request over IPv6 if the app is dual stack: some stacks count IPv4 and IPv6 as different clients. Try changing the case of the URL path or adding a trailing slash: if the limiter matches paths as strings, /login and /Login may be counted separately. Each of these is a one-minute test.

## 5. Test what happens after the limit

A 429 response is only half the control. Does the limit reset after the stated window, or does the client stay blocked? The most interesting case is the login endpoint: a limit that locks the account instead of the IP lets an attacker lock out any user they want, which is an abuse vector of its own. I test lockout behaviour with my own two accounts, never with a real user's account.

## 6. Test the expensive operations separately

General API limits often sit at the gateway and count every request equally. The expensive endpoints need their own, tighter limits. A password reset that sends an email should have a much lower limit than a read-only GET. I check whether the reset endpoint has a separate limit by sending a handful of resets to my own test address and watching for a 429 or a throttle message. If ten resets in a minute all go through, the app is an open relay for SMS and email bombing, and the fix is a per-target limit, not just a per-IP one.

## 7. What a good fix looks like

A limit that works has four properties. It counts the right identity: the authenticated user plus the IP, not a header the client controls. It has a separate, lower limit for expensive actions. It fails closed: when the limiter is down, requests are rejected or queued, not passed through unlimited. And it is monitored: repeated 429s from one source should raise an alert, because that is either an attacker probing or an integration misbehaving, and both need attention. The fix is usually a token bucket or fixed window at the gateway, with per-endpoint overrides, and the test is the same burst I ran in step 3, repeated after the fix.

The question that matters is not whether the API has a rate limit. It is whether the limit survives contact with an attacker who reads the headers, changes one header, and tries again. That takes ten minutes to test, and it is one of the highest value tests in an API assessment.
