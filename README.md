<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/d2c233ed-ff80-4979-8987-8a34e0ae1d33" />

### **Morphs FileRenamer — Production Architectural Overview & Technical Specification**
**Version Baseline:** v2.6  
**Cryptographic Product Symbol:** `]` (ASCII 93)  
**Target Environment:** Web / Mobile PWA / Android WebView Containers (AppCreator24, Web2Android, Hermit) / Desktop

---

### **1. Executive Overview & Application Identity**
**Morphs FileRenamer** is an air-gapped, zero-dependency, client-side batch file renaming and archive re-packaging workstation. Engineered specifically to overcome Android WebView file system sandboxing and low-memory mobile browser constraints, it provides a 4-stage pipeline that ingests loose files, directory trees, or raw `.zip` archives, applies a multi-layered rule engine, validates conflicts in real time, and exports renamed datasets through local storage, cloud staging, shell automation, or direct background piping into Termux.

---

### **2. Four-Stage Workspace Pipeline**

#### **Stage 1: Ingestion & Device Linking (`Pick`)**
* **Additive Queue Ingestion:** Supports incremental additions across multiple sessions without wiping staged files.
* **Format Agnostic:** Ingests loose files via multiple-file pickers, directory trees via native File System Access API (`showDirectoryPicker`) with webkit directory fallbacks, and `.zip` archives.
* **ZIP Fingerprint Engine:** Generates dual-ended CRC-32 slice fingerprints from headers and footers to intercept and block accidental duplicate imports.
* **Termux Server Sentry:** Live ping monitoring and local bridge handshake over `http://127.0.0.1:8765`.

#### **Stage 2: Sequential Rule Engine & Profile Management (`Rules`)**
* **12 Modular Atomic Rule Blocks:** Cascading execution where the output of Rule $N$ becomes the input to Rule $N+1$.
* **Quick Presets (1-Tap):** Pre-assembled pipelines for cleaning camera EXIF artifacts, stripping tags/brackets, normalizing web URLs, truncating long paths, and prepending sequential timestamps.
* **Persistent Rule Profiles (Pro):** 5 persistent storage slots in `localStorage` with slot summary tags and a designated **Startup Default Profile** that auto-loads when the application boots.

#### **Stage 3: Current vs. New Name Preview & Conflict Matrix (`Preview`)**
* **Bilateral Name Comparison:** Side-by-side visualization of original source paths and proposed transformed filenames.
* **Deterministic Conflict Radar:** Real-time hash collision map detecting identical output filenames within the same directory level, tagging them with `ERR: DUPLICATE` before disk commitment.
* **State Filtering & Pagination:** Filter by `All`, `Changed`, or `Conflicts`; pagination clamped to 25 items per page to maintain fluid 60fps rendering in mobile WebViews.
* **Selective Inclusions:** Per-file and bulk include/skip checkboxes to isolate specific targets from processing.

#### **Stage 4: Multi-Channel Export & Archival Engine (`Save`)**
* **Zero-RAM ZIP Builder:** Streams renamed files directly into structured `.zip` volumes without uncompressing payloads into device memory.
* **Volume Auto-Splitter:** Splits large datasets by file count (100, 250, 500, Unlimited) or data capacity (60 MB, 90 MB, 120 MB, 200 MB, Unlimited).
* **Delivery Multiplexer:**
  * **Direct / PC:** Native blob anchor download.
  * **Direct Termux Pipe:** Raw binary streaming over `PUT/POST` directly into `/sdcard/` without downloading via the browser.
  * **In-Place Script (`rename_files.sh`):** Generates a localized Bash script that directly renames files on Android/Linux internal storage without copying or re-packing data.
  * **Cloud Relay:** Ephemeral 1-hour secure HTTPS bridge (Litterbox / TmpFiles) generating short-links for quick sharing.
  * **Audit Map (`.csv`):** Comma-separated rename manifest recording original names, transformed names, inclusion states, and relative directory paths.

---

### **3. Specialized Engineering & Core Subsystems**

#### **3.1 Zero-RAM ZIP & Fast-Slice Engine**
* **Surgical Byte Extraction:** Uses custom Central Directory and EOCD parsers to locate individual compressed data chunks inside imported `.zip` archives.
* **Zero-Recompression Passthrough:** Existing compressed ZIP streams are copied byte-for-byte into the new archive structure with modified headers, bypassing inflate/deflate cycles and eliminating memory bloat.
* **4-Way Sliced Slicing CRC-32:** Implements a multi-table lookup (`CRC_TABLES[0..3]`) processing 4 bytes per cycle for uncompressed loose files, coupled with an asynchronous read-ahead prefetch queue to prevent main-thread stuttering.
* **Pause, Resume & Clean Stop Signals:** User-controlled execution loop allowing paused packing during UI switching, cancellation of in-flight XHR transfers, and clean stops that safely seal the archive at the nearest completed entry.

#### **3.2 Termux Localhost Bridge Architecture**
* **Local Daemon:** Generates an embedded Python 3 script executing a multi-threaded `ThreadingHTTPServer` bound to `127.0.0.1:8765`.
* **Private Network Access (PNA) Compliance:** Sends explicit CORS headers (`Access-Control-Allow-Private-Network: true`, `Access-Control-Allow-Origin: *`) to comply with modern Chromium loopback security restrictions.
* **Auto-Collapsing Sentry:** Continuously audits daemon availability via lightweight `HEAD`/`GET` pings; automatically minimizes configuration panels when the server goes live.

#### **3.3 Universal Downloader Engine**
* **Wrapper Detection:** Detects restricted WebViews (`AndroidAppBridge`, `;\s*wv\b`) where browser downloads fail or throw URI exceptions.
* **Fallback Cascade:** Dispatches file data via Native Share Sheet (`navigator.share`) $\rightarrow$ Ephemeral HTTPS bridge $\rightarrow$ Desktop Blob Anchor $\rightarrow$ Fallback modal with auto-copied links.

---

### **4. Rename Rule Hierarchy & Capabilities**

| Tier Required | Rule Identifier | Core Capabilities |
| :--- | :--- | :--- |
| **Free** | `case` | Upper, Lower, Sentence case, and Title Case with optional extension preservation. |
| **Free** | `insert` | Injects custom string tokens at Prefix (start), Suffix (end), or specific character indices. |
| **Donation** | `cleanup` | Decodes `%20` URLs, converts spaces $\leftrightarrow$ underscores, removes dots, collapses repeat spaces/underscores, and strips edge delimiters. |
| **Donation** | `serialize` | Custom counter with starting values, step increments, zero-padding (1–8 digits), position modes (prefix/suffix/replace), and separators. |
| **Standard** | `replace` | Multi-target search and replace with comma-separated inputs, case matching, and extension isolation. |
| **Standard** | `strip` | Strips paired parentheses `(...)`, square brackets `[...]`, and curly braces `{...}`. |
| **Standard** | `truncate` | Clamps filename lengths to a fixed character ceiling from the beginning or the end. |
| **Pro** | `extension` | Converts extensions to lower/upper case, or swaps extensions completely. |
| **Pro** | `newname` | Overwrites base filenames entirely while preserving extensions (designed to pair with serializers). |
| **Pro** | `foldername` | Extracts parent or root directory names and prepends, appends, or replaces the base name. |
| **Pro** | `datetime` | Extracts file creation/modification timestamps or system time using structured masks (`yyyy-mm-dd_hh-mm-ss`, `dd-mm-yyyy`, custom). |
| **Pro** | `regex` | Full JavaScript Regular Expression pattern replacement with flag controls (`g`, `i`). |

---

### **5. Cryptographic Licensing & Tier Entitlements**
* **Key Engine Binding:** Uses the standard 12-character complement checksum geometry bound to Product Symbol `]` (ASCII 93).
* **Tier Gating Architecture:**
  * **Core Free:** Up to **5 renames per batch**, access to `case` and `insert` rules, Light/Dark themes, Small/Medium fonts.
  * **Donation Supporter (`'D'`):** Up to **10 renames per batch**, unlocks `cleanup` and `serialize` rules, `.CSV` audit map exports, Supporter Bronze Crown, and Matrix Green theme.
  * **Standard Tier (`'S'`):** Up to **20 renames per batch**, unlocks `replace`, `strip`, and `truncate` rules, 3 quick presets, subfolder flattening, `rename_files.sh` in-place script generation (<500 lines crash guard), Cyber themes, and Large font.
  * **Pro Premium Tier (`'P'`):** **Unlimited renames**, unlocks all 12 rules, all 6 presets, 5 Saved Rule Profile slots + startup default profile, custom volume auto-splitter, direct Termux HTTP server integration, cloud link creation, all 10 themes + 2-theme Custom Mixer, and XL font.
* **Progressive UI Disclosure:** Higher tier activations progressively remove lower tier upgrade prompts; the license key input field automatically hides once Pro status is attained.

---

### **6. Mobile Ergonomics, Display & WebView Hardening**
* **Theme Studio (10 Themes + Custom Mixer):**
  * Built-in WCAG AAA palettes: *Soft Slate Light (Default), Dark Stealth, Matrix Green, Cyber Yellow, Cyber Pink, Dracula Purple, Blood Matrix, Nordic Frost, Solarized Ocean, and Sunset Amber*.
  * **Theme Mixer (Pro):** Interpolates color tokens between any two selected themes across a 0–100% blend ratio slider, validating and locking foreground/background text contrast above 4.5:1.
* **Hardware Safe Buffer:** Dynamic deadzone toggle adding a 52px hazard-striped buffer at the top of the viewport to shift interactive elements clear of camera notches and cracked digitizer zones.
* **Android WebView History Shield:** Intercepts hardware back button events via `window.history.pushState` and `popstate` listeners, ensuring modal sheets close without exiting the container app.
* **In-Memory Master Hot Reset:** Destroys active file caches, unregisters IndexedDB databases, terminates active workers/XHR pipes, purges `localStorage`, and restores the factory baseline purely in RAM without calling `location.reload()`.
