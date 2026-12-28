# TryHackMe: Intro to Digital Forensics

| Field | Details |
|---|---|
| **Platform** | [TryHackMe — Intro to Digital Forensics](https://tryhackme.com/room/introdigitalforensics) |
| **Category** | Digital Forensics / DFIR / Metadata Analysis |
| **Difficulty** | Easy |
| **Date** | 2026-12-29 |
| **Tools Used** | `pdfinfo`, `exiftool`, Online Maps (Google Maps / Bing Maps) |

---

## 1. Objective
Understand the fundamentals of digital forensics, learn the standard evidence-handling and investigation lifecycle, and apply metadata analysis tools (`pdfinfo` and `exiftool`) to a practical forensic case involving a PDF document and an extracted JPEG image.

---

## 2. Core Concepts

### Task 1: Introduction to Digital Forensics
**Digital forensics** is the application of computer science to identify, preserve, analyze, and present digital evidence for legal or investigative purposes. Relevant evidence spans both **digital devices** (desktops, laptops, smartphones, tablets, digital cameras) and **digital media** (USB flash drives, SD cards, external hard drives, optical media).

Investigations generally fall into two categories:
* **Public-sector investigations:** Conducted by law enforcement or government agencies as part of criminal or civil proceedings.
* **Private-sector investigations:** Conducted by corporate teams (in-house or outsourced) in response to internal policy violations or corporate incidents.

### Task 2: The Digital Forensics Process
Handling digital evidence properly is critical so that findings remain intact and admissible in court.

**At the Scene:**
1. **Obtain Legal Authorization:** Never collect or search devices without proper search authority.
2. **Acquire Evidence:** Collect target devices and storage media carefully (running systems require specialized live-acquisition procedures).
3. **Establish a Chain of Custody:** Document every individual who handles, transfers, or stores the evidence, along with timestamps and purpose, to prove no tampering occurred.
4. **Secure & Transport:** Store items in tamper-evident, protective containers. Use signal-blocking (Faraday) bags for mobile devices so they cannot connect to networks and be remotely wiped.

**At the Forensics Lab:**
1. Retrieve the evidence from secure storage.
2. **Create a Forensic Copy (Bit-for-Bit Image):** Use validated imaging tools and write-blockers so original data is never altered.
3. Return the original evidence to the secure container.
4. Perform all analysis exclusively on the forensic copy.

**Six Foundational Principles (Ken Zatyko):**
* **Proper search authority** — Legal right to acquire and examine the evidence.
* **Chain of custody** — Complete audit trail of evidence possession and handling.
* **Validation with mathematics** — Cryptographic hash functions (e.g., SHA-256, MD5) verify that forensic copies match the original bit-for-bit.
* **Use of validated tools** — Forensics software must be tested and proven reliable.
* **Repeatability** — Another qualified investigator using the same tools and steps should reach identical results.
* **Reporting** — Formal documentation presenting methodology, evidence, and conclusions.

---

## 3. Practical Investigation Walkthrough (Task 3)

### Scenario & Case Files
A cat named **Gado** has been kidnapped, and the kidnapper sent a ransom demand in MS Word format (converted to PDF with its embedded photo extracted). On the AttackBox, the case files are located in `/root/Rooms/introdigitalforensics`:

```bash
cd /root/Rooms/introdigitalforensics
ls
# letter-image.jpg  ransom-letter.doc  ransom-letter.pdf  ransom-lettter-2.zip
```

### Step 1: Document Metadata Analysis (`pdfinfo`)
Rich document formats like MS Word and exported PDFs retain embedded metadata—including the author name, software creator, and creation/modification timestamps.

Inspect `ransom-letter.pdf` using `pdfinfo` (part of the `poppler-utils` package):

```bash
pdfinfo ransom-letter.pdf
```

Reviewing the `Author` field in the output reveals the identity associated with the document's creation (`Ann Gree Shepherd`).

### Step 2: Image EXIF Analysis (`exiftool`)
Digital photos store **EXIF (Exchangeable Image File Format)** metadata containing camera details, capture settings, timestamps, and—when location services are enabled—exact **GPS coordinates**.

Inspect `letter-image.jpg` using `exiftool` (part of `libimage-exiftool-perl`):

```bash
exiftool letter-image.jpg
```

Two key forensic artifacts stand out:
1. **Camera Model Name:** Identifies the exact hardware used to take the photograph (`Canon EOS R6`).
2. **GPS Position:** Reveals the latitude and longitude where the photo was captured (`51 deg 30' 51.90" N, 0 deg 5' 38.73" W`).

### Step 3: Geolocation
Replace `deg` with the degree symbol (`°`) and remove extra spaces so mapping services can parse the coordinates:

```text
51°30'51.9"N 0°05'38.7"W
```

Searching these coordinates in Google Maps or Bing Maps pinpoints the exact location where the photo was taken: **Milk Street** (London).

---

## 4. Security & DFIR Takeaways
* **Never Work on Originals:** Always verify hashes before and after imaging, and conduct analysis strictly on forensic copies to preserve courtroom admissibility.
* **Metadata Leaks Sensitive Intelligence:** Even seemingly harmless documents and photos routinely leak author usernames, software versions, device models, and exact physical locations.
* **Operational Hygiene (OPSEC):** Organizations should sanitize/strip document properties and EXIF data (e.g., `exiftool -all= image.jpg`) before publishing files externally.

---

## 5. Key Takeaway
Digital forensics relies equally on **rigorous process** (chain of custody, cryptographic hashing, working on copies) and **artifact analysis**—even basic metadata inspection with `pdfinfo` and `exiftool` can tie an anonymous file directly to a person, a specific camera, and a street address.
