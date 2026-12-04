---
name: chrome-gemini-repair
description: Restore Chrome's Gemini entry or make the Gemini side panel usable on macOS and Windows. Covers two distinct failures that are often confused: (a) the toolbar "Ask Gemini" button disappeared, fixed by patching Chrome Local State, and (b) the button is there but the panel says Gemini is not available in your region, fixed by disabling QUIC so the proxy is not bypassed. Use when the user says Chrome Gemini, "Ask Gemini", "Gemini in Chrome", Chrome AI side panel, the toolbar Gemini entry disappeared, "Gemini 尚未覆盖你所在的地区", or "Gemini 目前不支持你所在的地区". Exclude generic Gemini web app issues, Chrome language changes, search-enhancement toggles, browser history cleanup, or account eligibility troubleshooting unless the user explicitly asks for those separately.
---

# Chrome Gemini Repair

## Scope

Two failures, two different fixes. Diagnose first; patching the wrong layer wastes an hour.

| Symptom | Layer | Fix |
| --- | --- | --- |
| No "Ask Gemini" / "Open Gemini in Chrome" button anywhere | Local Chrome state | Patch `Local State` (below) |
| Button exists, panel says "无法使用 Chrome 中的 Gemini / 尚未覆盖所有地区" | Server-side IP geolocation | Disable QUIC (below) |

Both are needed on a proxied machine that never had the entry. Doing only one looks like "还是不好使".

## Diagnose First

Ask Google where it thinks you are. The footer of a Google search result page is authoritative:

```bash
open -a "Google Chrome" "https://www.google.com/search?q=test&hl=en"
```

Read the footer: `Tokyo, Japan - From your IP address` is fine; `Shanghai, China` means traffic is leaking past the proxy.

`curl` is the control group — it speaks only TCP, so it always follows the HTTP proxy. On macOS the system proxy is readable; on Windows pass `--proxy` explicitly if your client uses one:

```bash
# macOS
PROXY="$(scutil --proxy | awk '/HTTPProxy/{h=$3} /HTTPPort/{p=$3} END{print h":"p}')"
curl -s --max-time 15 -x "http://$PROXY" https://ipinfo.io/json | jq -r '.country+" "+.city'

# Windows (PowerShell)
# curl.exe -s --max-time 15 -x "http://127.0.0.1:<port>" https://ipinfo.io/json
```

If curl reports a foreign exit but Chrome's search footer reports China, the cause is QUIC (UDP 443) escaping an HTTP-only proxy. That is the common case and it is why patching `Local State` alone never fixes the region error.

## Layer 1: Restore the Entry

Quit Chrome completely — a helper process left running rewrites `Local State` on exit and silently undoes the patch:

```bash
# macOS
osascript -e 'tell application "Google Chrome" to quit' >/dev/null 2>&1 || true
sleep 2; pkill -f "Google Chrome.app" 2>/dev/null || true
for i in {1..20}; do pgrep -f "Google Chrome" >/dev/null || break; sleep 1; done

# Windows (cmd)
# taskkill /IM chrome.exe /T /F
# timeout /t 2 >nul
```

Patch `Local State`. Besides the three fields the original tutorial touched, two hidden safe-seed country fields also hold `cn` and must be corrected:

```bash
node <<'NODE'
const fs = require('fs'), os = require('os'), path = require('path');
const CC = process.env.COUNTRY || 'us';   // any Gemini-supported country: us, jp, sg, tw…
const dir = process.platform === 'win32'
  ? path.join(process.env.LOCALAPPDATA, 'Google/Chrome/User Data')
  : path.join(os.homedir(), 'Library/Application Support/Google/Chrome');
const p = path.join(dir, 'Local State');
const LAST = fs.readFileSync(path.join(dir, 'Last Version'), 'utf8').trim();
const d = JSON.parse(fs.readFileSync(p, 'utf8'));
d.variations_country = CC;
if (Array.isArray(d.variations_permanent_consistency_country)) {
  d.variations_permanent_consistency_country[0] = LAST;
  d.variations_permanent_consistency_country[1] = CC;
}
d.variations_safe_seed_permanent_consistency_country = CC;
d.variations_safe_seed_session_consistency_country = CC;
d.profile = d.profile || {};
d.profile.info_cache = d.profile.info_cache || {};
d.profile.info_cache.Default = d.profile.info_cache.Default || {};
d.profile.info_cache.Default.is_glic_eligible = true;
d.is_glic_eligible = true;
fs.writeFileSync(p, JSON.stringify(d));
NODE
```

Back up `Local State` first (`cp` to `~/.codex/chrome-gemini-repair-backups/<ts>/`, or `copy` on Windows) and keep the backup until the user confirms it works.

`variations_country` and the session seed can be rewritten to the country Chrome detects on next launch. That is fine as long as it is a supported one — what must stay is `is_glic_eligible: true` plus the QUIC flag from Layer 2.

## Layer 2: Fix the Region Error

Disable QUIC via Chrome's own labs flag — persistent across normal double-click launches, no launch arguments to remember. `@2` is the Disabled index:

```bash
node <<'NODE'
const fs = require('fs'), os = require('os'), path = require('path');
const dir = process.platform === 'win32'
  ? path.join(process.env.LOCALAPPDATA, 'Google/Chrome/User Data')
  : path.join(os.homedir(), 'Library/Application Support/Google/Chrome');
const p = path.join(dir, 'Local State');
const d = JSON.parse(fs.readFileSync(p, 'utf8'));
d.browser = d.browser || {};
const labs = new Set(d.browser.enabled_labs_experiments || []);
labs.delete('enable-quic@1');
labs.add('enable-quic@2');
d.browser.enabled_labs_experiments = [...labs];
fs.writeFileSync(p, JSON.stringify(d));
NODE
open -a "Google Chrome"      # macOS
# start chrome                # Windows
```

Equivalent manual route: `chrome://flags` → "Experimental QUIC protocol" → Disabled → Relaunch.

## Verification

Field checks only prove the file was written, not that Gemini works — do not report success on `jq` output alone. Re-run the Google search footer check and confirm it names a supported country, then open the panel and confirm it shows the greeting ("…接下来想聊点什么？") instead of the region notice.

```bash
node -e 'const fs=require("fs"),os=require("os"),p=require("path");
const d=p.join(process.platform==="win32"?p.join(process.env.LOCALAPPDATA,"Google/Chrome/User Data"):p.join(os.homedir(),"Library/Application Support/Google/Chrome"),"Local State");
const j=JSON.parse(fs.readFileSync(d,"utf8"));
console.log({v:j.variations_country,sp:j.variations_safe_seed_permanent_consistency_country,ss:j.variations_safe_seed_session_consistency_country,glic:j.profile?.info_cache?.Default?.is_glic_eligible,labs:j.browser?.enabled_labs_experiments});'
```

## Don't Bother With

Verified not to fix this: Chrome UI language / `--lang=en-US`, system locale, "Make searches and browsing better", clearing Chrome data, reinstalling Chrome, editing passwords/cookies/history, `--variations-override-country=us` on its own, and the account's country-association form (it can already read "United States - California" while the panel still fails).

After Chrome updates, recheck `chrome://flags` — the labs flag can be reset on a major version bump.
