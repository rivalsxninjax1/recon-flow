# Modern Subdomain Recon & Vulnerability Discovery Chain (2025/2026)

This is the recon methodology most active bug bounty hunters use today, built almost entirely around the **ProjectDiscovery toolchain** (the team behind `httpx` and `nuclei`, which you're already using) plus a few best-in-class companions. It replaces the older 2019–2020 style chain (wfuzz, assetfinder, aquatone, altdns) with faster, actively maintained, better-integrated tools that all pipe cleanly into each other.

---

## Install Everything (Go-based, one-time setup)

```bash
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
go install github.com/projectdiscovery/dnsx/cmd/dnsx@latest
go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
go install github.com/projectdiscovery/katana/cmd/katana@latest
go install github.com/d3mondev/puredns/v2@latest
go install github.com/lc/gau/v2/cmd/gau@latest
go install github.com/ffuf/ffuf/v2@latest
go install github.com/sensepost/gowitness@latest
go install github.com/Josue87/gotator@latest
```

Make sure `$(go env GOPATH)/bin` is in your `PATH` (you already fixed this earlier).

---

## Stage 1 — Passive Subdomain Discovery

**Goal:** find subdomains without touching the target directly (stealthy, fast, foundational).

### `subfinder` — the modern replacement for `assetfinder` + passive `amass`
```bash
subfinder -d nahamstore.com -all -silent -o subs_passive.txt
```
- `-all` — queries every configured source (Certificate Transparency logs, VirusTotal, Shodan, etc. if API keys are set)
- `-silent` — clean output, just hostnames, no banner
- Faster and pulls from more sources than `assetfinder` ever did; `assetfinder` is effectively unmaintained now

### `amass` (still worth running alongside, not replacing)
```bash
amass enum -passive -d nahamstore.com -o subs_amass.txt
```
Amass still has some unique data sources subfinder doesn't, so many hunters run both and merge results:
```bash
cat subs_passive.txt subs_amass.txt | sort -u > subs_merged.txt
```

### `gau` — passive URL/endpoint harvesting from archives
```bash
gau nahamstore.com --subs > urls_from_archives.txt
```
- `--subs` — includes all subdomains, not just the apex domain
- Pulls from Wayback Machine, Common Crawl, AlienVault OTX — finds old/forgotten pages still technically live
- Still actively maintained, no replacement needed

### `katana` — modern companion to `gau` (active crawling, not just archives)
```bash
katana -u https://nahamstore.com -d 3 -jc -o urls_from_crawl.txt
```
- `-d 3` — crawl depth
- `-jc` — also parse JavaScript files for hidden endpoints/URLs (huge for finding hidden API routes)
- This is the actively-maintained modern addition that didn't exist in the 2020 walkthrough

---

## Stage 2 — DNS Resolution + Wildcard Filtering (fixes your exact frustration)

**Goal:** confirm which of your passively-found subdomains actually resolve, and — critically — **filter out wildcard DNS noise automatically**, which is the "everything resolves to the same page" problem you kept hitting manually.

### `puredns` — this is the direct fix for your wildcard issue
```bash
puredns resolve subs_merged.txt --resolvers resolvers.txt -w resolved.txt
```
- Automatically tests each domain for wildcard DNS before trusting brute-force/permutation results
- Excludes wildcard catch-all matches from the output *before you ever see them*
- This replaces the manual `grep -v "8.8.8.8"` workaround you did by hand — puredns does this detection natively

Get a resolvers list first if you don't have one:
```bash
curl -s https://raw.githubusercontent.com/trickest/resolvers/main/resolvers.txt -o resolvers.txt
```

### `dnsx` — fast bulk DNS resolution/validation (companion/alternative to puredns)
```bash
cat subs_merged.txt | dnsx -silent -a -resp -o resolved_dnsx.txt
```
- `-a` — resolve A records
- `-resp` — show the resolved IP next to each hostname (helps you visually spot repeated/wildcard IPs immediately)

---

## Stage 3 — Active/Brute-Force Subdomain Discovery

**Goal:** find subdomains that were never publicly indexed (not in passive sources).

### `ffuf` — the modern replacement for `wfuzz` (VHost fuzzing)
```bash
ffuf -u http://nahamstore.thm -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt \
  -H "Host: FUZZ.nahamstore.thm" -fc 404 -fs 65
```
- `-fc 404` — filter out (hide) 404 responses
- `-fs 65` — filter out responses of a specific size (same concept as wfuzz's `--hw`)
- Much faster than wfuzz, actively maintained, doesn't have wfuzz's pycurl/OpenSSL compatibility warnings

### `dirsearch` / `gobuster` — still current, no replacement needed
```bash
dirsearch -u http://stock.nahamstore.thm/
gobuster dir -u http://nahamstore.thm/ -w /usr/share/dirb/wordlists/common.txt -o gobuster_out.txt
```
Both are still actively maintained and standard — no change from before, just remember `-o` on gobuster to save output (dirsearch auto-saves already).

---

## Stage 4 — Permutation (Smart Guessing Based on Known Real Subdomains)

**Goal:** generate intelligent variations like `dev-shop`, `shop-api` based on subdomains you've already confirmed — the technique that found `nahamstore-2020-dev` in your original walkthrough.

### `gotator` — modern replacement for `altdns`
```bash
gotator -sub resolved.txt -perm words.txt -depth 1 -numbers 3 -mindup -adv -md > permutations.txt
```
- `-sub` — your confirmed real subdomains
- `-perm` — your wordlist (dev, test, api, staging, etc.)
- `-depth 1` — how many permutation passes to run
- `-numbers 3` — also tries appending numbers (0–3), useful for patterns like `nahamstore-2020`
- `-adv` — advanced permutation patterns (more combination styles than altdns had)
- `-md` — removes duplicate/redundant permutations automatically

### Then resolve + wildcard-filter the permutations immediately
```bash
puredns resolve permutations.txt --resolvers resolvers.txt -w resolved_permutations.txt
```
This is the step that would have automatically solved your "hundreds of subdomains all showing the same placeholder page" problem — puredns filters the wildcard noise here, before you even run httpx.

---

## Stage 5 — Liveness Check + Tech Fingerprint + Screenshots (all-in-one now)

**Goal:** confirm which resolved hosts are actually live web services, and get a visual/technical snapshot of each — combining what used to require `httpx-toolkit` + separately `aquatone`.

```bash
cat resolved_permutations.txt | httpx -silent -sc -title -td -screenshot -srd screenshots/ -o httpx_results.txt
```
- `-sc` — status code
- `-title` — page title
- `-td` — tech detection (server, framework, CMS)
- `-screenshot` — takes a screenshot via headless Chrome (this is the built-in replacement for `aquatone`, which is now archived/dead)
- `-srd screenshots/` — directory to save screenshots

**Filtering out placeholder/wildcard noise by title** (your manual technique, still valid as a final sanity check even with puredns upstream):
```bash
grep -v "Setup Your Hosts File" httpx_results.txt > real_candidates.txt
```

**If you want a browsable HTML report of screenshots** (aquatone's old strength), use `gowitness` instead:
```bash
cat resolved_permutations.txt | gowitness scan file -f -
gowitness report server
```
Then open `http://localhost:7171` for a clickable gallery, clustering similar-looking pages — the direct modern equivalent of aquatone's HTML report.

---

## Stage 6 — Automated Vulnerability Scanning

**Goal:** run thousands of known vulnerability/misconfiguration checks automatically.

```bash
cat real_candidates.txt | nuclei -o nuclei_findings.txt
```
Still the industry standard, no replacement needed. Optional refinements:
```bash
nuclei -l real_candidates.txt -severity medium,high,critical -o nuclei_important.txt
```
- `-severity` — focus only on more impactful findings first, since info-level noise (missing headers, tech-detect) can bury real issues in a large scan

---

## Stage 7 — Manual Testing (Where the Real Bugs Are Found)

Automated tools get you 80% of the way; the actual exploitable bugs (like your IDOR) almost always come from manual testing of specific functionality:

- Use **Burp Suite** (Proxy + Repeater + Intruder) to manually test parameters, especially on any API endpoints found via `katana`'s JS-parsing or `dirsearch`
- Look specifically for: ID-based endpoints (IDOR), auth bypass, business logic flaws, XSS reflections nuclei only flagged as "possible" (like the one in your scan — always verify manually, nuclei's `xss-fuzz` template has false positives)

---

## Full Chain, One Screen (Copy-Paste Reference)

```bash
# 1. Passive discovery
subfinder -d nahamstore.com -all -silent -o subs_passive.txt
amass enum -passive -d nahamstore.com -o subs_amass.txt
cat subs_passive.txt subs_amass.txt | sort -u > subs_merged.txt

# 2. Resolve + wildcard filter
puredns resolve subs_merged.txt --resolvers resolvers.txt -w resolved.txt

# 3. Active brute-force (optional, if passive coverage seems thin)
ffuf -u http://nahamstore.thm -w wordlist.txt -H "Host: FUZZ.nahamstore.thm" -fc 404

# 4. Permutation on confirmed subdomains
gotator -sub resolved.txt -perm words.txt -depth 1 -numbers 3 -adv -md > permutations.txt
puredns resolve permutations.txt --resolvers resolvers.txt -w resolved_permutations.txt

# 5. Liveness + fingerprint + screenshots
cat resolved_permutations.txt | httpx -silent -sc -title -td -screenshot -srd screenshots/ -o httpx_results.txt
grep -v "Setup Your Hosts File" httpx_results.txt > real_candidates.txt

# 6. Vuln scanning
cat real_candidates.txt | nuclei -severity medium,high,critical -o nuclei_findings.txt

# 7. Manual testing in Burp Suite for anything promising
```

---

## Quick Reference — Old Tool → Modern Replacement

| Old (2019–2020 walkthrough) | Modern Replacement | Why |
|---|---|---|
| `wfuzz` | `ffuf` | Faster, actively maintained, no SSL/pycurl issues |
| `assetfinder` | `subfinder` | More sources, actively maintained |
| `knockpy` (brute mode) | `subfinder` + `puredns` | More reliable, wildcard-aware |
| `altdns` | `gotator` | More permutation patterns, actively maintained |
| `aquatone` | `gowitness` or `httpx -screenshot` | aquatone is archived/dead |
| Manual `grep -v "8.8.8.8"` | `puredns` (built-in wildcard filtering) | Automated, no manual noise-filtering needed |
| N/A (didn't exist) | `katana` | Modern JS-aware active crawler, finds hidden API endpoints |
| `dirsearch`, `gobuster`, `httpx-toolkit`, `nuclei` | **No change** | Still current, actively maintained, industry standard |

---

## The Core Lesson From Your Session

The single biggest upgrade for you specifically is **`puredns`** — it directly solves the exact problem you kept running into (hundreds of subdomains all resolving to the same wildcard/placeholder page). Instead of brute-forcing or permuting first and manually filtering noise afterward with `grep`, puredns tests for wildcard DNS *before* returning results, so the noise never reaches you in the first place. Everything else in this modern chain is largely the same philosophy as what you already did — just faster, better-integrated tools built by the same team (ProjectDiscovery) so they pipe into each other with minimal glue code.
# recon-flow
