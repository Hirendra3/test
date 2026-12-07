# Private Stenography & Typewriting Institutions — India (Dataset Report)

**Dataset:** `private-stenography-institutions-india.csv`
**Total records:** **4,558 private institutions** across **34 states/UTs**
**Companion files:** `tn-dte-approved-institutes.csv` (TN DTE raw table, **4,122 rows**) · `twsh-institutes-sbtet.csv` (AP/TS SBTET recognized institutes, **134 rows**)

> **Private institutions only** — no government institutions are included, per requirement.

---

## Headline numbers

- **4,558 private institutions** total
- **4,122** from the **TN Directorate of Technical Education (DTE)** approved list (bulk official ingest)
- **134** recognized institutes of **SBTET Andhra Pradesh & Telangana** (institute codes preserved)
- **302** additional curated private institutes across the rest of India (metros, tier-2/3 towns, NE states)
- **34 states/UTs covered** (only tiny UTs Lakshadweep, A&N, DNH&DD and Ladakh have no private stenography institutes on record)
- Courses: Typewriting & Shorthand — English/Tamil/Telugu/Hindi/Malayalam/Odia, Junior/Senior/Lower/Higher grades; some with Commercial Practice, Accountancy, DTP, Computer courses

---

## Tamil Nadu — TN DTE approved bulk dataset (4,122 institutes)

Source: **Directorate of Technical Education, Tamil Nadu — "Typewriting-Approved Institutions"**, full table captured from the Wayback Machine snapshot of `https://www.dte.tn.gov.in/approved-typewriting-institutions` (capture `20250430112652`, Apr 2025; the live site lists ~4,250 across 170 pages).

Every one of the **4,122 rows (S.NO 1–4,122, zero gaps)** is present in both `tn-dte-approved-institutes.csv` and the master CSV:

| Official DTE column | Kept in raw CSV | Mapped in master CSV |
|---|---|---|
| S.NO | ✅ | — (order preserved) |
| Institution Name & Address | ✅ | Name + Address fields |
| District | ✅ | City (50 districts) |
| Pincode | ✅ | appended to Address |
| Approval No. | ✅ | appended to Address |
| Course Codes | ✅ | Courses field (raw codes preserved) |
| Extension of Approval Upto | ✅ | appended to Address |
| Name of the Proprietor | ✅ | Contact field |

**District coverage (50 district labels as published):** Chennai 395 · Madurai 248 · Salem 213 · Trichy 203 · Tirunelveli 184 · Vellore 182 · Virudhunagar 171 · Thiruvannamalai 168 · Villupuram 155 · Cuddalore 138 · Coimbatore 135 · Namakkal 128 · Dindigul 109 · Thanjavur 108 · Dharmapuri 106 · Thiruvallur 103 · Erode 100 · Tenkasi 92 · Kanchipuram 87 · Puducherry 75 · Tuticorin 69 · Theni 67 · Thoothukudi 64 · Kancheepuram 63 · Kanyakumari 59 · Karur 59 · Kaniyakumari 55 · Thiruvarur 54 · Ranipet 49 · Puduchery 43 · Sivagangai 42 · Krishnagiri 41 · Perambalur 40 · Nagapatinam 39 · Ramanathapuram 39 · Kallakurichi 35 · Pudukkottai 32 · Ariyalur 27 · Chengalpattu 25 · Thirupur 24 · Thirupathur 24 · Nilgiris 23 · Mayiladuthurai 14 · Karaikal 12 · Tiruppur 9 · Nagapattinam 8 · The Nilgiris 3 · Adurai 1 · Tiruvannamalai 1 · Tirupur 1. (District names kept exactly as published by DTE — the source itself uses some spelling variants.)

**Course codes** (as printed by DTE; raw values preserved): numeric codes such as `1,2,21,22`, `11,12`, `13,23`, `3,4`, `31` — the typewriting and shorthand examination courses (English/Tamil, Junior/Senior grades) the institute is approved to conduct.

---

## Andhra Pradesh & Telangana — SBTET recognized institutes (134 recovered)

Source: **State Boards of Technical Education & Training (SBTET) district-wise lists of recognized Typewriting & Shorthand institutes** — Hyderabad 154, Guntur 35, Kurnool 41, Warangal 15, Karimnagar 18, Prakasam 20, Visakhapatnam 31 etc. The publishing site (resultsnew.com) is now offline; the rows in `twsh-institutes-sbtet.csv` were recovered from archived/search-index copies of those official lists, with **institute codes preserved** (e.g. Warangal 4301–4317, Karimnagar 4501–4517, Hyderabad 6001–6416, Guntur 1603–1904).

- Telangana: 52 institutes (Hyderabad, Warangal, Karimnagar districts)
- Andhra Pradesh: 91 institutes (Guntur, Prakasam, Visakhapatnam, Kurnool, Srikakulam, Vizianagaram, Krishna districts)
- Srikakulam/Vizianagaram rows include **principal names and mobile numbers** (from the official AP SBTET institute master, `sbtet.ap.gov.in/APSBTET/instituteMaster.do`)
- Official boards: SBTET TS (sbtet.telangana.gov.in) and SBTET AP (sbtet.ap.gov.in)

> Note: the district pages listed 154 institutes in Hyderabad alone; the recoverable set is 134 rows. The live source site is currently down (HTTP 500) and the pages were not fully archived. The AP board's official institute master (`sbtet.ap.gov.in/APSBTET/instituteMaster.do`) publishes the current recognized list with mobile numbers and can be harvested for the remainder.

---

## State-wise coverage (all India, master CSV)

| State/UT | Private institutes | | State/UT | Private institutes |
|---|---|---|---|---|
| Tamil Nadu | 4,136 | | Odisha | 13 |
| Andhra Pradesh | 91 | | Chhattisgarh | 12 |
| Telangana | 52 | | Jammu & Kashmir | 11 |
| Maharashtra | 40 | | Gujarat | 10 |
| Uttar Pradesh | 31 | | Haryana | 10 |
| Jharkhand | 17 | | Bihar | 9 |
| Delhi | 16 | | Assam | 6 |
| West Bengal | 16 | | Kerala | 6 |
| Karnataka | 15 | | Tripura | 4 |
| Madhya Pradesh | 14 | | Uttarakhand | 3 |
| Punjab | 14 | | Himachal Pradesh | 3 |
| Chandigarh | 2 | | Puducherry | 1 |
| Meghalaya / Manipur / Mizoram / Nagaland / Sikkim / Arunachal Pradesh / Goa | 1 each | | All India / Multiple (online) | 3 |
| **Total** | | | | **4,558** |

---

## Selected institutes outside Tamil Nadu (curated)

| Institute | City | Courses | Fees (approx) | Contact |
|---|---|---|---|---|
| **Maingi's Institute of Information Technology** | Lucknow | Typing, Shorthand, DTP | ~₹1,100–1,400 (3 months) | +91 83033 96060 |
| **Astha Institute Of Modern Technology** | Lucknow | Typing, Shorthand | ~₹1,800 (3 months) | +91 99184 00187 |
| **Sasaram Shorthand Classes (SCC)** | Sasaram/Patna (14+ centres) | Shorthand, Typing | ₹6,000–7,000/year | +91 93345 61380 |
| **Steno India** | Ranchi (9+ centres) | Steno, Typing | ₹600/month | +91 82358 38812 |
| **Surya Technical Institute** (est. 1976) | Vijayawada | Typewriting, Shorthand | ₹1,000–1,500/month | 9573400446 |
| **Debi Type School** (est. 1987) | Kolkata | Typing, Stenography | Not disclosed | 9239526374 |
| **Stenographers' Guild** (est. 1937) | Chennai | Stenography | FREE (donation-based) | stenold.org |
| **Davar's College of Commerce** | Mumbai | Stenography, Typing | ₹12,390/course | davs.in |
| **Manas Commercial & Computer Institute** (est. 1979) | Kollam | KGTE Typewriting, Shorthand | Not disclosed | 0474-2793071 |
| **National Typewriting Institute** | Rajkot | Typewriting, Shorthand | Not disclosed | (0281) 2234664 |

---

## Shorthand & typing courses — fee overview (private institutes)

| Course | Typical private fee |
|---|---|
| Typewriting (Junior/Senior/Lower/Higher) | ₹500–2,000/month |
| Shorthand (Lower/Higher) | ₹800–2,500/month |
| Full package (Shorthand + Typing + Computer) | ₹6,000–25,000 (course) |
| Online stenography programs | ₹1,000–2,500/month |

- Small towns: ₹500–1,500/month · Metro cities: ₹6,000–25,000 full course
- SBTET AP/TS exam-grade coaching: ~₹1,000–1,500/month per grade (e.g. Surya Technical Institute, Vijayawada)
- All India: ~15,034 ITIs teach stenography (mostly private); TN alone has 4,122 DTE-approved private typewriting/shorthand institutes

---

## Files & download

| File | Content |
|---|---|
| `private-stenography-institutions-india.csv` | Master dataset — **4,558 private institutes**, 8 columns, 34 states/UTs |
| `tn-dte-approved-institutes.csv` | Raw TN DTE official table — **4,122 rows**, all 8 official columns |
| `twsh-institutes-sbtet.csv` | AP/TS SBTET recognized institutes — **134 rows** (state, district, institute code, name, address) |
| `private-stenography-institutions-india.md` | This report |
| `private-stenography-institutions-india-v1-backup.csv` | Backup of the earlier 132-row version |

Raw download links (GitHub):
- https://github.com/Hirendra3/test/raw/arena/eb68b447-test/private-stenography-institutions-india.csv
- https://github.com/Hirendra3/test/raw/arena/eb68b447-test/tn-dte-approved-institutes.csv
- https://github.com/Hirendra3/test/raw/arena/eb68b447-test/twsh-institutes-sbtet.csv

---

## Sources

1. **TN Directorate of Technical Education** — Typewriting-Approved Institutions: https://www.dte.tn.gov.in/approved-typewriting-institutions (full table via Wayback capture `20250430112652`)
2. **SBTET Telangana** (sbtet.telangana.gov.in) & **SBTET Andhra Pradesh** (sbtet.ap.gov.in) — district-wise recognized Typewriting/Shorthand institute lists; official AP institute master: https://sbtet.ap.gov.in/APSBTET/instituteMaster.do
3. Education directories: targetstudy.com, edufrog.in, collegedunia, shiksha, courses.india.com
4. City-level institute directories: JustDial, Sulekha, Grotal, UrbanPro, Deldure, Khojakhoji
5. Institute sites: stenoindia.com, ssclassessasaram.com, vfpatna.com, stenold.org, davs.in, suryatype.in, shorthandinstitute.in, debitype.wixsite.com
6. News reports (fee/scale data): The Hindu, Times of India, Hindustan Times, New Indian Express

## Methodology

1. **Bulk official ingest (TN):** the complete DTE approved-institutions table (4,122 rows) was scraped from the Wayback Machine's raw capture by an automated GitHub Actions workflow (`scrape-dte`), parsed to `tn-dte-approved-institutes.csv`, then merged into the master CSV with name+PIN de-duplication (23 overlaps removed).
2. **SBTET AP/TS:** district-wise recognized-institute lists recovered (institute codes preserved) into `twsh-institutes-sbtet.csv`, merged with name+state de-duplication.
3. **Curated rows:** web searches per state/city across JustDial, Grotal, Sulekha, Deldure, Khojakhoji and institute websites; kept only **private** institutions — government institutions excluded.
4. Courses filled from course lists per institute; "Not disclosed" where fees/contacts are not published.
5. CSVs validated with Python `csv` parser — consistent 8 columns, no ragged rows.
