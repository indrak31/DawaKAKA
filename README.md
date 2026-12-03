# DawaKaka 💊

> **Build with Gemini · Puneri Metro Hackathon (Pre-DevFest Pune 2026)**  
> **Track:** Civic and Community Tools

DawaKaka helps Indian families and seniors spot identical, low-cost Jan Aushadhi (PMBJP) generic equivalents on their pharmacy bills and prescriptions—without altering what their doctor prescribed.

---

## Project Status

**Stage 1: Idea & Architecture Plan Only**  
There is no pre-built code in this repository. Our team will build, test, and deploy the live prototype from scratch on **December 5, 2026**, during the Pink Line Metro hackathon.

---

## The Problem

At local medical stores across India, everyday families—especially older adults managing chronic conditions—regularly overpay **50% to 85%** on monthly medicine bills. Prescriptions typically list expensive branded formulations alongside optional supplement upsells, written in hurried handwriting that most patients cannot easily decode. As a result, identical, government-backed **Jan Aushadhi (PMBJP)** generic salts remain hidden in plain sight.

---

## How DawaKaka Works

1. **Snap or Upload:** Take a photo of a pharmacy bill or handwritten prescription (or upload an image).
2. **Read & Extract:** **Gemini Vision** (via Google AI Studio / Antigravity) reads the prescription or bill to extract each medicine's brand name, exact chemical salt, strength, and billed MRP. It strictly parses what is written—never diagnosing or changing the prescribed medicine.
3. **Price & Salt Check:** DawaKaka matches each chemical salt and strength against a verified Jan Aushadhi (PMBJP) price reference (with Search Grounding as a fallback), flags optional supplement or vitamin upsells, and calculates both immediate bill savings and estimated annual savings in ₹.
4. **Puneri Kaka Breakdown & Counter-Card:**
   - Plays a witty, straightforward **Marathi-Hinglish "Puneri Kaka"** audio summary so elders and family members actually understand what they are paying for.
   - Generates a polite **bilingual counter-card** that patients can show at the clinic or pharmacy to confirm the identical-salt generic swap with their doctor or licensed pharmacist.

---

## Planned Tech Stack

- **Vision & Reasoning:** Gemini Vision API (Google AI Studio / Antigravity) with Search Grounding fallback
- **Backend & Hosting:** Google Cloud Run *(live deployment URL coming Dec 5, 2026)*
- **Frontend:** Clean, mobile-first web interface built for quick camera uploads and readable bilingual output

---

## Team

**AISSMS Institute of Information Technology, Pune**
- Indra Kurkute
- Aalok
- Yash
- Sukanya

---

## Safety Disclaimer

DawaKaka is an informational price-transparency and prescription-reading tool—not a medical service. It does not prescribe, diagnose, or modify treatment plans. Always confirm any generic or identical-salt substitution with a qualified doctor or licensed pharmacist before changing how you take your medication.
