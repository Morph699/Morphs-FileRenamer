<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/37d490cf-1e9b-455d-9a98-dc3fe8608b0a" />

Morphs FileRenamer v1.0 feature set:

Batch rename thousands of files and .zip archives directly on Android or
desktop. Stack 11 rename rules (New Name, Counters, Dates, CleanUp, Spaces
\leftrightarrow _, RegEx), preview Current vs. New Names live, and export
gigabyte-scale .zip volumes at high speed.

Full Description (Storefront / Product Page)

Morphs FileRenamer is a lightweight, offline-first batch file renamer built for
Android WebViews, Termux, and desktop browsers—engineered to handle large
archives (tested on 1.27 GB / 3,223+ files) smoothly without crashing or
freezing your device.

Load .zip archives, loose files, or folders into an additive queue, stack custom
rename rules, inspect every change side-by-side, and export cleanly.

Key Features

  - Additive Queue & Duplicate .ZIP Guard: Load multiple .zip archives (all file
    types supported), individual files, and folders into one unified queue.
    Built-in .ZIP CRC-32 fingerprinting instantly catches repeat archive imports
    so you never duplicate work.
  - 11 Stackable Rename Rules: Add, edit, toggle on/off, and reorder (▲ / ▼)
    rules in any sequence:
      - Set New Name: Replace messy original filenames with a clean new base
        name while keeping extensions intact.
      - Serialize / Counter: Add 001_, 002_ numbering with custom start, step,
        zero-padding, and separators.
      - Date / Time Stamp: Insert file modified dates or current date/time
        (yyyy-mm-dd_hh-nn-ss).
      - CleanUp: Decode %20, convert spaces \leftrightarrow underscores (_),
        collapse double underscores (__), and trim edges.
      - Find & Replace (Multi-Term): Strip or replace multiple comma-separated
        tags at once (e.g., _exifzero, IMG_, PXL_).
      - Strip Brackets & Truncate: Remove (...), [...], {...} tags and shorten
        extra-long filenames cleanly.
      - Change Case, Insert, RegEx & Extension: Convert to Title Case, Sentence
        case, UPPERCASE, lowercase, insert text at any index, run RegEx
        patterns, and normalize extensions.
  - 6 One-Tap Quick Presets: Instantly apply 001_Date_Time_Name, CleanUp + Title
    Case, Shorten Long Names, Strip (...) & [...], Strip IMG_ & _exifzero, or
    001_NewName_Date.
  - Live Dual-Column Preview: Compare Current Name vs. New Name before saving,
    with automatic Duplicate Conflict Detection, search/filter (All, Changed,
    Conflicts), per-file include/skip checkboxes, and fast pagination.
  - High-Speed Zero-RAM .ZIP Packer & Termux Bridge:
      - Powered by a 4-way Slice-by-4 CRC-32 engine and lossless pass-through
        .ZIP repacking—with pause/resume/stop controls, optional folder
        flattening, and auto-split volume caps.
      - Auto-Connecting Termux Server (127.0.0.1:8765): Pipes renamed .zip
        volumes straight to /sdcard/ with no file-size limits, or exports a
        smart rename_files.sh script to rename files in-place on Android
        storage.
      - Direct Save, Cloud Link & .CSV Map: Save directly on desktop/mobile,
        generate a temporary cloud download link (\le 95\text{ MB}), or export a
        .CSV rename log.
  - 10 WCAG AAA Themes + Custom Theme Mixer (#11): Includes 10 high-contrast
    themes, a live 2-theme Custom Theme Mixer with auto-contrast protection, 4
    typography sizes (Small, Medium, Large, XL), and a Safe Notch/Dead-Zone top
    buffer (🛡️).
  - 100% Private & Local: All file inspection, rule processing, and .zip
    repacking happen locally on your device.
