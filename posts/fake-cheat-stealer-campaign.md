# Inside a fake-cheat stealer campaign: how lure repos deliver malware

The most downloaded payload I found in a week of hunting was a
Valorant cheat. Its GitHub release had 234 downloads. The
executable inside is not a cheat: its own assembly manifest names
it `pe_stub`, its strings include `PE_STUB_DEFENDER_WIDE` and
`PE_STUB_NO_DEFENDER_EXCL`, and it packs six more executables
inside it. The cheat is a costume. The binary's real job is to
arrange Windows Defender exclusions and unpack whatever comes
next.

Nothing in this post was executed. Every verdict came from static
analysis: file types, archive listings, strings, hashes and
decoded first layers. These are the mechanics eleven lure
repositories shared, the checklist I grade them with, and how to
verify and report them without running anything.

## 1. Fake release links and decoy source

A crypto "Auto-claimer" repo's README buttons, all labelled "Visit
Releases Page to Download", point at a raw zip in the repo tree.
The repo has no GitHub releases at all. The Rust application
in the source tree is a decoy that is never delivered. The zip
contains three files: a 25-byte `Launcher.cmd` that runs a bundled
executable, that executable (a LuaJIT interpreter), and
`icon.txt`, a 296 KB single-line file that is a virtualised,
string-encrypted Lua payload wearing a harmless name. If the code
you can read is not the code that runs, the readable code is part
of the lure.

## 2. The password is printed in the README

The same campaign's second arm has no code at all: a README, a
license, and a link to a password-protected archive on a file
host, password (1322) printed underneath. A password handed to
the victim defeats automated archive scanning by the host and
the platform. When an archive's password is public and its
contents are a "tool", the password is not protecting the user.
It is protecting the payload from scanners.

## 3. The zip that is not a zip

Two "Blood Strike Hack" repos ship a file named `Loader.zip` in
which the second character is a Cyrillic small letter о (U+043E),
not a Latin o. The file is not a zip but a RAR archive, and
inside there is no cheat, only two text files linking to a Google
Sites page. The text says, in terms, that GitHub prohibits
downloading third-party programs, "therefore we left a download
link in the archive": the hop exists to evade the platform's
rules, by the operators' own admission.

## 4. A redirector whose destination lives somewhere else

Two further campaigns, one a crypto claimer and one impersonating
Adobe, run the same GitHub Pages kit: a fake "Secure download
portal" that displays "Preparing your download", fetches a JSON
config hosted on a different account, base64 decodes one field,
and redirects the visitor. The Adobe arm adds fabricated badges
(67K visitors, 43K subscribers) and pushes the download through a
URL shortener. A page that fetches its target from a remote
config is a pointer the operator can re-aim, not a download page.

## 5. Instructions that disarm the victim first

The Adobe lure's install guide explains a block away
as a missing certificate, calls "the file is 100% safe", and
instructs the reader to open Windows Security, switch off
real-time protection, and install as administrator. The cheat
network's instructions say "Disable Defender antivirus
protection" as a plain install step. Treat this as a top-tier
indicator: no legitimate install guide needs you defenceless
first.

## 6. The feature list is the theft

The claimer lure advertises "Safe wallet integration (private key
or hardware wallet)" and promises "Private keys stored locally
and encrypted", and the decoy source asks the user to save a
private key to disk beside a hardcoded payout address. Read
feature lists like an auditor: when the secret a tool requests is
exactly the asset it claims to manage, the request is the theft
mechanism.

## The two-minute checklist

Grade any suspicious repo on four groups: one indicator is a
curiosity; one from each group is a verdict.

- **Distribution:** the download button leaves the repo's own
  releases; an archive password printed in the README; brand
  impersonation; SEO stuffing and fake badges.
- **Execution:** a launcher script beside a bundled interpreter;
  obfuscated single-line blobs; a redirect destination fetched
  and decoded at runtime; run-as-administrator instructions.
- **Theft mechanism:** the tool asks for private keys or seed
  phrases; the binary cares about antivirus exclusions, not the
  advertised feature.
- **Provenance:** account and repo created minutes apart;
  README-only history; no code where code is the product;
  identical templates across accounts.

## Verify without running anything

Work in a quarantine directory; treat every file as data. The
`file` command exposes the RAR wearing a `.zip` name. An archive
listing (`unzip -l`) shows the three-file launcher shape.
`strings` finds the stub and Defender strings in a binary, or,
in an encrypted blob, finds only library names, which is itself
the signal. Hash everything (`sha256sum`) and look the hashes
up on VirusTotal before concluding; detections corroborate a
static verdict. Decode the first layers, and let decoding cut
both ways: two repos I opened for `eval(atob(...))` turned out
benign. Obfuscation is a question, not an answer.

## Report, do not engage

Use GitHub's report-abuse form: "Active Malware or Exploits" for
payload and lure repositories, "Spam or inauthentic Activity" for
engagement farming. Report the file-host link through the host's
abuse channel, and lure pages and lookalike domains to Google
Safe Browsing. Attach the hashes. Do not open an issue or
contact the account: both warn the operator. The campaigns
described here were reported through those routes.

## Indicators of compromise

- Auto-claimer payload zip (SHA-256):
  `084eff0958f552834d89e9534247cfa90102b20a091c6cda764d59fc8abf38e6`
- Loader RAR shared by the Blood Strike repos (SHA-256):
  `21101aa4c41d85b1ae264c020d4ba96041b1283bb7d629795b80c848b18e0686`
- Valorant-HK.exe from the 234-download release (SHA-256):
  `b43866cec329650bff964813ff8cebb93b50a537434ff7fc561a542891f74e8d`
- Hardcoded payout address in the decoy source:
  `0x519e9aa581E8A00cf4aa51ffc85B5E2BD2BECA75`

The repeatable patterns are now checks in SecretSweep, my
secrets and lure scanner, as of v1.2: the redirector signature,
the lure links, the antivirus-disable instructions. Lures
evolve; the checklist is the part that lasts.
