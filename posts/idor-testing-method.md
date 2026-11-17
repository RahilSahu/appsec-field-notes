# IDOR testing method: finding broken access control without touching other people's data

An insecure direct object reference, IDOR, is what happens when an
application uses an identifier you supply, an invoice number, a
document id, to fetch an object, and never checks whether that
object belongs to you. In the OWASP API Security Top
10 the same bug is called Broken Object Level Authorisation, and
it sits at number one: the impact is direct, other people's
records. The good news is that you can prove it completely with
two accounts you own. You never need to open a real user's data.

## 1. Know which direction you are testing

Access control fails in two directions. Horizontal: you are a normal
user, and you reach another normal user's objects, a peer's invoice,
order or profile. Vertical: you are a low-privilege user, and you
reach objects or functions reserved for a higher role, an admin
report or another tenant's settings. Test and report them
separately: the fixes and the severity differ. Most IDORs I find
are horizontal, in ordinary view and download endpoints.

## 2. Set up two accounts you own

Create account A and account B on the target, with the same role,
and use A to create real content: orders, documents, messages.
Record every object id A creates, from the requests themselves, in
Burp or the browser's network tab. B stays empty on purpose. The
whole test is one question: logged in as B, can I read or change
any of A's objects? Both accounts are yours, so the evidence is
clean and no real user is ever touched.

## 3. Understand the ids before you swap them

- **Sequential integers** (`/invoices/1042`): the easiest case. If
  B can fetch 1042 and it is A's invoice, you are done, and every
  other invoice is one guess away.
- **UUIDs and random ids**: unguessable is not the same as
  authorised. Ids leak in shared links, emails, exports and other
  API responses. Take A's UUID from A's own session and replay it
  as B. If it opens, the only defence was obscurity, which is not
  an authorisation check.
- **Encoded ids**: base64 or hex that decodes to a plain integer or
  email address. Decode before judging difficulty; an encoded
  sequential id is a sequential id.
- **Composite ids** (`/accounts/12/documents/7`): test each part
  separately. Apps often check that account 12 is yours, then fetch
  document 7 from anyone.

## 4. Replay as B, everywhere the id travels

Swap A's id into B's requests in every position: the URL path,
query parameters, JSON body fields (`{"invoiceId": 1042}`), form
fields, and headers or cookies carrying an account or tenant id.
Two tricks catch what a plain swap misses. First, add a second id
parameter (`?id=<B's>&id=<A's>`): frameworks disagree about which
value wins, and the authorisation check and the data fetch
sometimes read different ones. Second, test the API behind the web
UI: API endpoints routinely skip checks the web layer has. In
GraphQL, try the global node field with A's id
(`node(id: "...")`), a common path to objects with no per-type
check.

## 5. Decide what counts as proof

A 200 status is not proof. B might be seeing B's own version of the
page, a public object, or a generic shell with no data in it. Proof
is a body comparison: B's response contains A's data, a marker you
planted in A's object, such as a unique string in the document
title, matching what A sees. Run the controls too: B requests B's
own equivalent object, and a non-existent id, so you know what
legitimate and denied responses look like. Traps to rule out:
objects public by design, shared workspaces where B was actually a
member, and cached responses served to everyone. If the content
is genuinely A's and B has no legitimate path to it, you have the
finding.

## The checklist

1. Two accounts, same role, both mine; A creates objects, B empty.
2. Every object id A owns, recorded from A's own traffic.
3. Each id replayed as B: path, query, body, headers, API and web.
4. Second-parameter and GraphQL node variants tried.
5. Proof is A's content in B's response, checked against controls.
6. Change actions tested the same way (edit, delete), using only
   objects A created.

## Rules I do not break

Only test targets you are authorised to assess, and only ever
request objects belonging to your own test accounts. The moment
A's content comes back as B, stop: that is the proof, and pulling
more records adds harm, not evidence. Never open or store a real
user's object. Report with both sides, A's request, B's request
and the matching content, so a developer can reproduce it in
minutes.

## How to fix it

1. **Check authorisation on every object access, server-side.**
   The query should effectively be "fetch object X where the owner
   is the caller", not "fetch X, then check".
2. **Derive ownership from the session, not the request.** If the
   client must send an account id for the server to know whose data
   to return, the design is the bug.
3. **Treat unguessable ids as defence in depth only.** Random ids
   slow enumeration; they are not an access control.
4. **Test it like an attacker would.** Add the two-account replay
   to your regression tests, so the check survives refactors.

Access control is a promise the server makes about every object.
Test it with your own data: it either holds or it does not.
