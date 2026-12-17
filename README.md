# CIP-B102 Practical Lab 02 — Command-Line Forensic Investigation Using The Sleuth Kit (`Ch01InChap01.dd`)

**Examiner:** Wendell Twumasi  
**Course & Module:** ICDFA — Foundations of Computer and Digital Forensics (`CIP-B102`, Module 2: The Sleuth Kit Tutorial)  
**Evidence Image:** `Ch01InChap01.dd` (Authorised ICDFA Training Image, `1,474,560` bytes)  
**Environment:** Kali GNU/Linux Rolling (`2026.3` / VM label `kali-linux-2026.2-virtualbox-amd64`) in Oracle VirtualBox; The Sleuth Kit `v4.15.0`  
**Examination Date:** December 15, 2026  

---

## 1. Scenario & Scope

This lab presents a command-line digital forensic examination of the raw disk image `Ch01InChap01.dd` on Kali Linux using **The Sleuth Kit (TSK) v4.15.0**, distinct from the Autopsy GUI examination in Practical Lab 01. All analysis was performed strictly read-only: `Ch01InChap01.dd` was locked with `0444` (`-r--r--r--`) permissions, never mounted read-write, never modified, and excluded from the supporting submission archive (`CIP-B102-Lab02-Wendell-Twumasi.zip`, `2,367,809` bytes across `37` files). Outputs and recovered artifacts were written to `~/CIP-B102-Lab02/reports` and `~/CIP-B102-Lab02/recovered`.

---

## 2. Evidence Register & Hashes

| Attribute | Recorded Forensic Detail |
| :--- | :--- |
| Evidence Filename | `Ch01InChap01.dd` |
| Provenance / Source | ICDFA Module 2 Sleuth Kit Tutorial authorised training image |
| Measured File Size | `1474560` bytes (`1,474,560` bytes) |
| File Type (`file`) | DOS/MBR boot sector, OEM-ID `"'k0nIHC"`, `224` root entries, `2880` sectors, `9` sectors/FAT, `18` sectors/track, FAT12 |
| MD5 Hash | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 Hash | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| Preservation Controls | Read-only permissions `-r--r--r--` (`0444`), read-only TSK commands only, excluded from submission ZIP |

---

## 3. Chain-of-Custody Log

| Timestamp | Action | Custodian / Tool | Integrity & Location Notes |
| :--- | :--- | :--- | :--- |
| Dec 15, 2026 (`~03:57`) | Workspace & TSK check | Wendell Twumasi (`mkdir`, `fls -V`) | Created `~/CIP-B102-Lab02` (`evidence`, `recovered`, `reports`, `screenshots`); verified TSK `v4.15.0`. |
| Dec 15, 2026 (`~03:50`–`04:23`) | Hashing & read-only lock | Wendell Twumasi (`file`, `stat`, `md5sum`, `sha256sum`, `chmod 0444`) | Saved hashes to `reports/image_md5.txt` and `reports/image_sha256.txt`; locked `Ch01InChap01.dd` read-only. |
| Dec 15, 2026 (`04:31`–`05:41`) | TSK analysis, recovery, `ifind` & ZIP | Wendell Twumasi (TSK `v4.15.0`, `xxd`, `strings`, `zip`) | Saved reports to `reports/`, recovered files to `recovered/`, and built ZIP (`2,367,809` bytes, `37` files) excluding raw image. |

---

## 4. Methods & File-System Enumeration

Key TSK and system commands executed during inspection:

```bash
img_stat Ch01InChap01.dd | tee ../reports/01_img_stat.txt
mmls Ch01InChap01.dd | tee ../reports/02_mmls.txt
fsstat Ch01InChap01.dd | tee ../reports/03_fsstat.txt
fls Ch01InChap01.dd | tee ../reports/04_fls_root.txt
fls -r Ch01InChap01.dd | tee ../reports/05_fls_recursive.txt
fls -r -d Ch01InChap01.dd | tee ../reports/06_deleted.txt && fls -r -d Ch01InChap01.dd | wc -l

