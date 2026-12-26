# Local ATS Resume X-Ray — 100% Client-Side, Zero-Upload PDF Parser

[![Zero Uploads: 100% Local](https://img.shields.io/badge/Privacy-100%25_Client--Side_Zero_Upload-brightgreen.svg)](#how-the-local-pdf-engine-works)
[![Bundle Size: 60.8 KB](https://img.shields.io/badge/Single_File-60.8_KB_Zero_CDN-blue.svg)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#license)

> **Weekend Launch Offer (Auto-Applied via Links Below):** Code `LAUNCH` automatically discounts the optional **ATS-Proof Resume Rebuilder Kit from `$3.99` to `$2.49`** at checkout.

Stop uploading your personal resume (phone number, address, work history) to ad-heavy "free ATS checker" websites. **Local ATS Resume X-Ray** is a **60.8 KB zero-dependency, single-file HTML/JS binary PDF parser** that runs 100% inside your browser — showing you the exact scrambled text an Applicant Tracking System extracts in under 1 second.

<p align="center">
  <a href="https://p054007089.itch.io/ats-resume-xray" target="_blank" rel="noopener">
    <img src="https://img.itch.zone/aW1hZ2UvNTc0NjI1Ni8zNDgxODExMi5wbmc=/original/tLaBJn.png" alt="Local ATS Resume X-Ray Side-by-Side PDF Diagnostic Interface" width="760" />
  </a>
</p>

<p align="center">
  <strong><a href="https://p054007089.itch.io/ats-resume-xray" target="_blank" rel="noopener">▶ Run Local ATS Resume X-Ray Free on itch.io (Zero Upload / Zero Signup)</a></strong>
  &nbsp;&middot;&nbsp;
  <a href="https://hocheung5.gumroad.com/l/ats-proof-resume-rebuilder-kit/LAUNCH" target="_blank" rel="noopener">Optional ATS-Proof Rebuilder Kit ($3.99)</a>
</p>

---

## 8 Silent ATS Resume Traps Detected Instantly

1. **Two-Column Reading-Order Collisions (`[2-COL MERGE]`)**: Flags horizontal X-coordinate overlaps where sidebars bleed straight across job titles and bullet points.
2. **Design-Tool PDF Exports**: Detects Canva / Figma / Illustrator metadata streams notorious for fragmented text boxes and unselectable vector outlines.
3. **Image-Only / Rasterized PDFs**: Catches flattened resumes that look crisp to humans but parse as completely blank pages to ATS bots.
4. **Missing `/ToUnicode` CMap Tables**: Exposes custom subset fonts whose glyph IDs decode into unreadable mojibake.
5. **Hidden or Missing Contact Signals**: Checks extractable email, phone, and LinkedIn/portfolio URLs in plain parsed text.
6. **Non-Standard Section Headings**: Flags creative headers that prevent ATS parsers from mapping Experience, Skills, and Education fields.
7. **Quantified Impact Density**: Measures concrete metrics (`%`, `$`, multipliers, counts) vs. vague duty lists.
8. **Weak Passive Verbs, Icon Fonts &amp; Skill-Bar Noise**: Spots star ratings, progress bars, and Unicode symbols that break keyword indexing — plus includes an optional **Target Job Description (JD) Keyword Coverage Scanner**.

## How the Local PDF Engine Works (Zero CDN, Zero Server)

Unlike wrappers that ship multi-megabyte worker bundles or POST your PDF to a backend, `ats_xray_free.html` (`60.8 KB`) parses raw PDF binary streams directly in vanilla JavaScript:
- Uses the browser's native **`DecompressionStream("deflate")`** API to unpack `FlateDecode` content streams locally.
- Parses embedded **`/ToUnicode` CMap tables** (`beginbfchar` / `beginbfrange`) to decode both **English and CJK (Traditional Chinese) CID-keyed fonts** accurately.
- Ships with **3 built-in real test cases** (a 32/100 Canva 2-column failure, a bilingual PM resume + JD scan, and a 96/100 single-column vector pass) and instant **English / Traditional Chinese** UI toggle (`?lang=en` / `?lang=zh`).

## Quick Start (Run 100% Offline in 5 Seconds)

```bash
git clone https://github.com/p054007089-ship-it/local-ats-resume-xray.git
open local-ats-resume-xray/ats_xray_free.html
```

Or run the hosted single-file tool directly on [itch.io](https://p054007089.itch.io/ats-resume-xray) — open DevTools → Network tab to verify **zero external network calls** when you drop a PDF.

<p align="center">
  <img src="https://img.itch.zone/aW1hZ2UvNTc0NjI1Ni8zNDgxODExOC5wbmc=/original/Hl9vY9.png" alt="Optional ATS-Proof Resume Rebuilder Kit Inside Preview" width="760" />
</p>

## Need to Rebuild a Broken Resume in 10 Minutes? (Optional Pro Kit)

This diagnostic scanner is **100% free and open**. If X-Ray flags your resume for 2-column collisions or Canva vector issues and you want an offline tool to rebuild a clean single-column pure-vector PDF right away:

- **[ATS-Proof Resume Rebuilder Kit v1.0 ($3.99 One-Time, Instant 347 KB ZIP)](https://hocheung5.gumroad.com/l/ats-proof-resume-rebuilder-kit/LAUNCH)**:
  - **Offline Single-Column Resume Rebuilder Pro HTML** (English &amp; CJK, A4 / US Letter, 3 clean Swiss layouts, live ATS score bar, JSON save/load, one-click `@media print` pure-vector PDF export with zero headers/footers)
  - **5 PyMuPDF-Verified Pure-Vector Sample Resumes (PDF)** (Senior SWE, SaaS PM, Data Analyst, Product/UX Designer, Bilingual Senior PM — 100% linear text extraction verified)
  - **8-Page ATS Survival Playbook 2027 (PDF)** (12-point checklist, XYZ impact formula, 60 strong action verbs, 10 Before &rarr; After rewrites)

## License &amp; Transparency

- The client-side `ATS Resume X-Ray` tool in this repository is open for free personal use and inspection (MIT).
- Verified in Headless Chrome across desktop &amp; mobile viewports (`0` console errors, `0` external network requests) against real English and CJK binary PDFs. AI coding and documentation assistants were used during authoring.
