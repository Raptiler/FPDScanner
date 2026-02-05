# FPD Scanner — Full Path Disclosure (Burp Suite Extension)

A lightweight Burp Suite extension that performs **passive scanning** for **Full Path Disclosure (FPD)** indicators in HTTP responses.

It detects both **Windows** and **Unix-like** filesystem paths inside response bodies and reports them as Burp **Scanner Issues**, highlighting the exact locations where paths were found.

---

## ✅ What it detects

### Windows paths
Finds typical Windows-style absolute paths, e.g.:
- `C:\inetpub\wwwroot\app\web.config`
- `D:\Projects\myapp\src\utils.py`

**Noise reduction included:** it uses a modified Windows path regex that attempts to ignore false positives like `d:\12` (and similar short numeric sequences).

### Unix-like paths
Finds absolute paths starting from common directories, e.g.:
- `/var/www/html/index.php`
- `/home/user/app/config.yml`
- `/etc/nginx/nginx.conf`

Directory roots covered include:
`Applications, System, Volumes, cores, etc, opt, sbin, usr, Library, Users, bin, dev, home, private, tmp, var`

---

## 🧠 How it works

### Passive scanning only
The extension registers as a Burp `IScannerCheck` and implements **`doPassiveScan()`**:

1. Extracts the response body from `baseRequestResponse`.
2. Searches for:
   - Windows paths using a dedicated regex
   - Unix paths using a directory-based regex
3. For each match:
   - collects the discovered path (for reporting),
   - calculates absolute offsets (including body offset),
   - adds Burp highlight markers over the match region.
4. If any matches were found:
   - returns a single `CustomScanIssue` with:
     - **Issue Name:** `Full Path Disclosure Detected`
     - **Severity:** `Information`
     - **Confidence:** `Certain`
     - **Details:** includes a deduplicated list of disclosed paths

### Deduplication
Burp issue deduplication is handled via `consolidateDuplicateIssues()`:
- if the **Issue Detail** is identical → the new issue is dropped.

Highlights are also deduplicated before being applied to the response.

---

## 📌 Where you’ll see results in Burp

When a match is found:
- A new issue appears in **Scanner → Issues** for the affected URL.
- The response is marked with highlights on the matched path strings.
- Issue detail contains:

- A generic finding message
- A “Disclosed paths” section with unique paths formatted as code

---

## 🚀 Installation

1. Burp Suite → **Extender** → **Extensions** → **Add**
2. Type: **Python**
3. Select the `.py` file (Jython 2.7)
4. Make sure Jython is configured in **Extender → Options → Python Environment**
5. Load the extension — you should see:
   - `Full Path Disclosure v.1.1 Extension Created By: Paweł Zdunek - AFINE Team`

---

## ⚠️ Notes

- This extension scans **response bodies only** (not headers).
- Findings are **informational** by default — use them as signals for:
  - framework error leakage
  - stack traces
  - misconfigured debug pages
  - unhandled exceptions returning server paths
- Regex-based detection is best-effort and may still produce occasional false positives depending on application content.

---
