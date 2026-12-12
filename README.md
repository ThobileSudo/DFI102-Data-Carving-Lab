# DFI102 – Data Carving and Deleted File Recovery

Practical lab report for **DFI102 – Introduction to Computer and Digital Forensics** (ICDFA).
Author: **Thobile Ngcobo** | Platform: Kali Linux (WSL)

## About
This lab covers recovering files without relying on file system metadata. I examined raw file bytes, rebuilt a file from hex, extracted an image hidden inside a Word document, verified evidence integrity with hashes, found deleted files with The Sleuth Kit, and carved deleted JPEGs from a USB image with Scalpel.

## Tools used
`xxd` · `file` · `grep` · `tr` · `binwalk` · `dd` · `hashdeep` · `md5sum` / `sha256sum` · `7-Zip` · `fdisk` · The Sleuth Kit (`fls`, `fsstat`) · `Scalpel` · ImageMagick

## Lab tasks
| Task | Description | Status |
|------|-------------|--------|
| 1 | Examination of binary file structures (JPEG header, footer, Exif metadata) | Done |
| 2 | Hexadecimal conversion and binary reconstruction | Done |
| 3 | Embedded file extraction (`binwalk` and `dd`) | In progress |
| 4 | USB image preparation and integrity verification | Pending |
| 5 | File system examination (`fdisk`, `fls`) | Pending |
| 6 | Automated carving with Scalpel | Pending |
| 7 | Forensic analysis and reporting | Pending |

## Key findings so far
- The sample JPEG starts with `FF D8 FF E1` (Start of Image + Exif) and ends with `FF D9` (End of Image).
- Embedded metadata showed the editing software, a timestamp and a name. These are leads, not proof, because metadata can be copied or edited.
- The JPEG was converted to plain hex and rebuilt with `xxd -r -p`. Size, `cmp`, SHA-256 and MD5 all matched, so the rebuild was byte-for-byte identical.
- The byte pattern `FF D9` appeared 41 times in the hex, which shows a signature match alone is not proof of a file boundary.

## Repository contents
```
├── report/        Lab report (PDF)
├── screenshots/   Terminal evidence from my own lab environment
├── logs/          Command logs and audit files
└── README.md
```

## Method and integrity
All work was done on working copies in an authorised lab using the supplied educational evidence. Original files were not modified, and hashes were recorded for verification.

## Limitations of data carving
Overwritten data cannot be recovered, fragmented files may come back damaged, and carved files lose their original names, paths and file system timestamps.

## Disclaimer
Created for educational purposes as part of coursework. Run these techniques only on evidence you are authorised to examine.
