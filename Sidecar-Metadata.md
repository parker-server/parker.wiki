# ****SCHEDULED TO BE IN NEXT (0.1.17) VERSION****

# 📖 Sidecar Metadata Guide

This guide explains how to use Sidecar Metadata files to customize descriptions for your Series and Volumes. While Parker automatically extracts information from your comic archives, sidecars allow you to maintain a "Single Source of Truth" on your file system without ever modifying your original .cbz or .cbr files.

Sidecars are simple text (`.txt`) or XML (`.nfo`) files placed directly within your comic folders. They allow you to maintain a "Single Source of Truth" on your file system for series and volume descriptions without ever modifying your original `.cbz` or `.cbr` archives.

---

## 📂 File Hierarchy & Placement

Parker resolves sidecar paths based on your library structure. It is **Boundary Aware**, meaning it will never look for metadata higher than your specific Series folder or in the Library Root itself.

### 1. Series Level
Place a `series.nfo` or `series.txt` at the root of your series folder.
* **Nested Structure**: `Library/Spider-Man/series.txt`
* **Flat Structure**: `Library/Spider-Man/series.txt` (where comics are also sitting directly in the series folder)

### 2. Volume Level
Place a `volume.nfo` or `volume.txt` inside a specific Volume subfolder.
* **Nested Structure**: `Library/Spider-Man/Vol 1/volume.txt`
* **Flat Structure**: `Library/Spider-Man/volume.txt` (This applies to the auto-generated "Volume 1" created for flat collections)



---

## 🛠️ Supported Formats

### Simple Text (`.txt`)
Create a file named `series.txt` or `volume.txt`. Parker will read the entire contents of the file and use it as the synopsis. 

> **Note**: Ensure the file is saved with **UTF-8** encoding to support special characters like smart quotes, accented characters, or dashes.

### XML Metadata (`.nfo`)
Parker supports industry-standard `.nfo` files compatible with Kodi, Jellyfin, and Emby. Using a high-performance `lxml` parser, Parker looks for the following tags in order of priority:
1. `<plot>`
2. `<summary>`
3. `<notes>`

**Example `series.nfo`:**
```xml
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<series>
  <title>The Amazing Spider-Man</title>
  <plot>Bitten by a radioactive spider, high school student Peter Parker gains the speed, strength and powers of a spider.</plot>
</series>
```

## 🚀 How it Works

**1. Automatic Detection**

If you have Watch Mode enabled, Parker's LibraryWatcher will detect the creation or modification of a .txt or .nfo file.

**2. High-Efficiency Scanning**

Parker uses a Container Reconciliation strategy:

- Single Pass: During a scan, Parker checks each folder for sidecars exactly once.

- Independence: Even if your 700+ comic files are skipped because their modified times haven't changed, Parker will still update the Series or Volume summary if it finds a modified sidecar file.

- First-Time Import: When you add a new series or volume, Parker immediately checks for sidecars to ensure the initial cache is accurate.

## ⚖️ Summary Priority Logic

Parker follows a strict hierarchy when deciding which description to display, ensuring your manual descriptions always win:

| Priority | Source | Behavior |
| :--- | :--- | :--- |
| **1. Sidecar File** | `.nfo` or `.txt` | The physical file in the folder takes absolute precedence. |
| **2. Issue Metadata** | `ComicInfo.xml` | Fallback: Uses the summary found inside the first issue of the series or volume. |
| **3. None** | N/A | If neither is found, the description area in the UI remains blank. |

## 💡 Troubleshooting

- Library Root: Parker will ignore sidecar files placed directly in the Library Root (e.g., C:\Comics\series.txt) to prevent metadata from "leaking" across unrelated series.

- Flat Folders: If both series.txt and volume.txt are in the same folder, Parker assigns each to its respective database model.

- Permissions: Ensure the Parker service has read access to these text/XML files on your host system.

- Automatic Clearance: If a sidecar file is deleted from your filesystem, Parker will detect the change during the next scan (or via Watcher) and clear the summary_override field in the database, reverting the display to the default issue-level metadata.
