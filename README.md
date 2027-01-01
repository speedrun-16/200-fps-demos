# 200 FPS Demo Archive

Personal best demo archive for the 200 FPS category.

## Statistics

| Metric | Value |
| :-- | --: |
| Maps | 147 |
| Archived PBs | 246 |
| Latest Update | 2027-01-01 |

## Structure

| Path | Contents |
| :-- | :-- |
| `manifest.json` | Repository summary and per-map manifest pointers |
| `maps/<map>/manifest.json` | Runs archived for one map |
| `maps/<map>/*.zip` | Demo archive files |

## Access

Use `manifest.json` as the entry point. Each map manifest contains archive filenames and byte ranges for files inside each zip.
