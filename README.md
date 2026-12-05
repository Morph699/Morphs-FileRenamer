<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/d2c233ed-ff80-4979-8987-8a34e0ae1d33" />

Morphs FileRenamer — Batch File Renamer & Archive Studio

Version: v2.6
Platforms: Mobile (Android / WebView / PWA) & Desktop Browsers

Overview

Morphs FileRenamer is an offline-first, zero-dependency batch file renaming and
.zip re-packaging tool designed to work smoothly on both desktop browsers and
mobile devices. Load loose files, entire folders, or .zip archives, build a
custom stack of rename rules, preview every change for duplicate conflicts
before committing, and export your renamed files locally, via a .sh script,
through a local Termux companion server, or via an optional temporary download
link.

4-Step Workflow

1.  Pick Your Files (1. Pick)

      - Additive Queue: Add loose files, folders, or .zip archives incrementally
        without losing previously staged items.
      - Duplicate Archive Protection: Automatically fingerprints imported .zip
        files to prevent accidental double-imports.
      - Local Termux Companion Check: On-demand connection test (🟢 Connected)
        for direct phone-storage saving.

2.  Build Your Rule Pipeline (2. Rules)

      - 12 Stackable Rules: Rules run in sequence from top to bottom—reorder,
        toggle, or edit any step at any time.
      - 1-Tap Quick Presets: Instant rule stacks for stripping brackets,
        cleaning camera prefixes (IMG_, _exifzero), shortening long filenames,
        normalizing spaces/case, and adding date/counter sequences.
      - Saved Rule Profiles (Pro): Save up to 5 custom rule presets locally and
        set a Startup Default profile that loads automatically.

3.  Preview & Conflict Check (3. Preview)

      - Side-by-Side Comparison: View Current Name vs. New Name and relative
        folder paths before exporting.
      - Live Duplicate Radar: Automatically flags filename collisions within the
        same folder (ERR: DUPLICATE) so you never overwrite files by accident.
      - Fast Filtering & Control: Filter by All, Changed, or Conflicts, search
        by filename, paginate smoothly, and include or skip individual files.

4.  Save & Export (4. Save)

      - Zero-Recompression .ZIP Builder: Repackages existing .zip entries
        directly without decompressing payloads into RAM, with Pause, Resume,
        and Clean Stop controls.
      - Volume Auto-Splitter (Pro): Split large exports by file count (100, 250,
        500, or Unlimited) or archive size (60 MB, 90 MB, 120 MB, 200 MB, or
        Unlimited).
      - Flexible Delivery Options:
          - Direct .ZIP Download: Save renamed .zip volumes directly to your
            device or via the system share sheet.
          - Termux Local Server (Pro): Stream unlimited .zip volumes or in-place
            rename scripts directly to your phone's storage over localhost.
          - In-Place Script (rename_files.sh) (Standard+): Generate a
            ready-to-run Bash script to rename up to 500 files directly in place
            on Android/Linux without re-packing.
          - Optional Cloud Download Link (Pro): Generate a temporary 1-hour
            HTTPS download link for .zip volumes up to 95 MB.
          - Rename Audit Map (.CSV) (Donation+): Export a full spreadsheet log
            of original names, new names, inclusion states, and paths.

All 12 Rename Rules

  - Change Case (Free) — Uppercase, lowercase, Sentence case, or Title Case
    (with optional extension preservation).
  - Insert Text (Free) — Add text as a prefix, suffix, or at a specific
    character index.
  - CleanUp (Donation+) — Decode %20 URLs, convert spaces \leftrightarrow
    underscores, replace dots with spaces, collapse repeated spaces/underscores,
    and trim edge underscores.
  - Serialize / Counter (Donation+) — Add sequential numbering (001, 002, etc.)
    with custom start, step, zero-padding (1–8 digits), separator, and position.
  - Find & Replace (Standard+) — Multi-term search and replace (comma-separated)
    with optional case-sensitivity and extension protection.
  - Strip Brackets (Standard+) — Remove (...), [...], and {...} tags and clean
    up leftover spacing.
  - Truncate (Standard+) — Shorten long filenames to a maximum character limit
    from the start or end.
  - Change Extension (Pro) — Convert extensions to lowercase/uppercase or
    replace them completely.
  - Set New Name (Pro) — Replace the entire base filename while keeping the
    original extension.
  - Insert Folder Name (Pro) — Prepend, append, or replace with the immediate
    parent or root folder name.
  - Date / Time Stamp (Pro) — Stamp filenames using the file's modified date or
    current system time (yyyy-mm-dd_hh-mm-ss, dd-mm-yyyy, or custom masks).
  - RegEx Replace (Pro) — Full JavaScript Regular Expression pattern matching
    and replacement with flags.

Editions & Tiers

  - Core Free: Up to 5 renamed files per batch, Change Case & Insert Text rules,
    Light & Dark themes, Small & Medium text sizes.
  - Donation Supporter: Up to 10 renamed files per batch, unlocks CleanUp &
    Serialize rules, .CSV Rename Map export, Supporter Crown, and Matrix Green
    theme.
  - Standard ($5.99): Up to 20 renamed files per batch, unlocks Find & Replace,
    Strip Brackets, Truncate, 3 Quick Presets, Flatten Subfolders,
    rename_files.sh script export, Cyber themes, and Large text.
  - Pro Premium ($11.99): Unlimited renamed files per batch, unlocks all 12
    rules, all 6 Quick Presets, 5 Saved Rule Profiles + Startup Default, Custom
    Volume Splitter, Termux Local Server streaming, Cloud Download Links, all 10
    high-contrast themes + Custom 2-Theme Mixer, and XL text.

Ergonomics & Privacy

  - 10 High-Contrast Themes + Custom Theme Mixer: Includes Light, Dark, Matrix
    Green, Cyber Yellow, Cyber Pink, Dracula, Blood Matrix, Nordic Frost,
    Solarized, and Amber, plus a Pro 2-theme color blender with automatic
    text-contrast protection.
  - Notch / Safe-Zone Buffer: One-tap top buffer to keep controls clear of
    camera notches and screen edges.
  - In-Memory Factory Reset: Instantly clears staged files, rules, and local
    preferences in RAM without reloading the page.
  - Local-First Processing: File inspection, rule previews, and .zip packaging
    run locally on your device—files are only uploaded if you explicitly choose
    the optional Cloud Link export.

Links & Support

  - Standard Tier: https://payhip.com/b/Qrqo6
  - Pro Premium Tier: https://payhip.com/b/ey9gE
  - Morphs Creations Store: https://payhip.com/morphscreations
  - Support & Tips: https://ko-fi.com/morph699 | https://paypal.me/morph699
