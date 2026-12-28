# TryHackMe: Intro to Digital Forensics — Lab Answers

| Field | Details |
|---|---|
| **Platform** | [TryHackMe — Intro to Digital Forensics](https://tryhackme.com/room/introdigitalforensics) |
| **Difficulty** | Easy |
| **Date** | 2026-12-29 |

---

## Task 1: Introduction to Digital Forensics

| # | Question | Answer |
|---|---|---|
| 1 | Consider the desk in the photo above. In addition to the smartphone, camera, and SD cards, what would be interesting for digital forensics? | `laptop` |

---

## Task 2: Digital Forensics Process

| # | Question | Answer |
|---|---|---|
| 1 | It is essential to keep track of who is handling it at any point in time to ensure that evidence is admissible in the court of law. What is the name of the documentation that would help establish that? | `Chain of Custody` |

---

## Task 3: Practical Example of Digital Forensics

| # | Question | Answer |
|---|---|---|
| 1 | Using `pdfinfo`, find out the author of the attached PDF file, `ransom-letter.pdf`. | `Ann Gree Shepherd` |
| 2 | Using `exiftool` or any similar tool, try to find where the kidnappers took the image they attached to their document. What is the name of the street? | `Milk Street` |
| 3 | What is the model name of the camera used to take this photo? Look for the Camera Model Name field, not the lens. | `Canon EOS R6` |

---

## Quick Command Reference

```bash
# Navigate to the task files on AttackBox
cd /root/Rooms/introdigitalforensics

# Extract PDF metadata (Author)
pdfinfo ransom-letter.pdf

# Extract Image EXIF metadata (Camera Model Name & GPS Position)
exiftool letter-image.jpg

# Formatted GPS coordinates for Google Maps / Bing Maps
# 51°30'51.9"N 0°05'38.7"W -> Milk Street
```
