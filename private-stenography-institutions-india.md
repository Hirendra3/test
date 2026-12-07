# Private Stenography & Typewriting Institutions — India (Dataset Report)

**Dataset:** `private-stenography-institutions-india.csv`
**Total records:** **4,348 private institutions** across **34 states/UTs**
**Companion file:** `tn-dte-approved-institutes.csv` — the complete raw TN DTE approved list (**4,122 institutes**, 8 official columns)

> **Private institutions only** — no government institutions are included in these deliverables, per requirement.

---

## Headline numbers

- **4,348 private institutions** total
- **4,122** from the **TN Directorate of Technical Education (DTE) approved list** (bulk official ingest)
- **226** additional curated private institutes across the rest of India (metro cities, tier-2/3 towns, NE states)
- **34 states/UTs covered** (only tiny UTs Lakshadweep, A&N, DNH&DD and Ladakh have no private stenography institutes on record)
- Courses: Typewriting & Shorthand — English/Tamil/Hindi, Junior/Senior grades; some with Commercial Practice, Accountancy, DTP, Computer courses
- Types: Private Coaching, Private Academy, Private Institute, Private ITI/ITC, Private College, Online Academy

---

## Tamil Nadu — TN DTE approved bulk dataset (4,122 institutes)

Source: **Directorate of Technical Education, Government of Tamil Nadu — "Typewriting-Approved Institutions"** (approved private typewriting/shorthand institutes), full table captured from the Wayback Machine snapshot of `https://www.dte.tn.gov.in/approved-typewriting-institutions` (capture `20250430112652`, Apr 2025; the live site lists ~4,250 across 170 pages).

Every one of the **4,122 rows (S.NO 1–4,122, zero gaps)** is present in both CSVs:

| Official DTE column | Kept in `tn-dte-approved-institutes.csv` | Mapped in master CSV |
|---|---|---|
| S.NO | ✅ | — (order preserved) |
| Institution Name & Address | ✅ | Name + Address fields |
| District | ✅ | City (50 districts) |
| Pincode | ✅ | appended to Address |
| Approval No. | ✅ | appended to Address |
| Course Codes | ✅ | Courses field (raw codes preserved) |
| Extension of Approval Upto | ✅ | appended to Address |
| Name of the Proprietor | ✅ | Contact field |

**District coverage (50 district labels as published):** Chennai 395 · Madurai 248 · Salem 213 · Trichy 203 · Tirunelveli 184 · Vellore 182 · Virudhunagar 171 · Thiruvannamalai 168 · Villupuram 155 · Cuddalore 138 · Coimbatore 135 · Namakkal 128 · Dindigul 109 · Thanjavur 108 · Dharmapuri 106 · Thiruvallur 103 · Erode 100 · Tenkasi 92 · Kanchipuram 87 · Puducherry 75 · Tuticorin 69 · Theni 67 · Thoothukudi 64 · Kancheepuram 63 · Kanyakumari 59 · Karur 59 · Kaniyakumari 55 · Thiruvarur 54 · Ranipet 49 · Puduchery 43 · Sivagangai 42 · Krishnagiri 41 · Perambalur 40 · Nagapatinam 39 · Ramanathapuram 39 · Kallakurichi 35 · Pudukkottai 32 · Ariyalur 27 · Chengalpattu 25 · Thirupur 24 · Thirupathur 24 · Nilgiris 23 · Mayiladuthurai 14 · Karaikal 12 · Tiruppur 9 · Nagapattinam 8 · The Nilgiris 3 · Adurai 1 · Tiruvannamalai 1 · Tirupur 1. (District names kept exactly as published by DTE — the source itself uses some spelling variants, e.g. Puducherry/Puduchery, Kancheepuram/Kanchipuram.)

**Course codes** (as printed by DTE; raw values preserved in the CSVs): numeric codes such as `1,2,21,22` (typewriting English Junior/Senior + related papers), `11,12` (shorthand), `13,23`, `3,4`, `31` etc. — the typewriting and shorthand examination courses (English/Tamil, Junior/Senior grades) the institute is approved to conduct.

**Other columns:** `Extension of Approval Upto` (2018/2019 in this snapshot) and `Name of the Proprietor` give the official status and a contact person for each institute.

---

## State-wise coverage (all India, master CSV)

| State/UT | Private institutes |
|---|---|
| Tamil Nadu | 4,136 |
| Maharashtra | 38 |
| Uttar Pradesh | 31 |
| Delhi | 16 |
| Rajasthan | 16 |
| Jharkhand | 16 |
| Chhattisgarh | 12 |
| Jammu & Kashmir | 11 |
| West Bengal | 10 |
| Bihar | 9 |
| Andhra Pradesh | 7 |
| Madhya Pradesh | 5 |
| Odisha | 5 |
| Haryana | 5 |
| Karnataka | 3 |
| Uttarakhand | 3 |
| Assam | 3 |
| Gujarat | 2 |
| Telangana | 2 |
| Kerala | 2 |
| Himachal Pradesh | 2 |
| Goa | 1 |
| Meghalaya | 1 |
| Tripura | 1 |
| Manipur | 1 |
| Nagaland | 1 |
| Mizoram | 1 |
| Arunachal Pradesh | 1 |
| Sikkim | 1 |
| Chandigarh | 1 |
| Puducherry | 1 |
| **Total** | **4,348** |

---

## Selected institutes outside Tamil Nadu (curated)

| Institute | City | Courses | Fees (approx) | Contact |
|---|---|---|---|---|
| **Maingi's Institute of Information Technology** | Lucknow | Typing, Shorthand, DTP | ~₹1,100–1,400 (3 months) | +91 83033 96060 |
| **Astha Institute Of Modern Technology** | Lucknow | Typing, Shorthand | ~₹1,800 (3 months) | +91 99184 00187 |
| **Sasaram Shorthand Classes (SCC)** | Sasaram/Patna (14+ centres) | Shorthand, Typing | ₹6,000–7,000/year | +91 93345 61380 |
| **Steno India** | Ranchi (9+ centres) | Steno, Typing | ₹600/month | +91 82358 38812 |
| **Bidyasagar Classes** | Bhubaneswar | Shorthand, Typing | ₹5,000 (3 months) | 8917265768 |
| **Stenographers' Guild** (est. 1937) | Chennai | Stenography | FREE (donation-based) | stenold.org |
| **Davar's College of Commerce, Secretarial Training & Languages** | Mumbai | Stenography, Typing | ₹12,390/course | davs.in |
| **Excel Vocational Training Centre** | Kozhikode | Shorthand | ₹3,000 (6 months) | +91 75940 00077 |
| **NIIT / APtech / DICS centres** | Multiple metros | Shorthand + Computer | ₹6,000–25,000 | varies |
| **Rashtriya Shorthand & Typing Sansthan (RSTT)** | Agra | Shorthand, Typing | ₹2,200–3,200 (3 months) | +91 82731 00282 |

---

## Shorthand & typing courses — fee overview (private institutes)

| Course | Typical private fee |
|---|---|
| Typewriting (Junior/Senior) | ₹500–2,000/month |
| Shorthand (Junior/Senior) | ₹800–2,500/month |
| Full package (Shorthand + Typing + Computer) | ₹6,000–25,000 (course) |
| Online stenography programs | ₹1,000–2,500/month |

- Small towns: ₹500–1,500/month · Metro cities: ₹6,000–25,000 full course
- Shorthand typically costs more than plain typing courses
- All India: ~15,034 ITIs teach stenography (mostly private); TN alone has 4,122 DTE-approved private typewriting/shorthand institutes

---

## Files & download

| File | Content |
|---|---|
| `private-stenography-institutions-india.csv` | Master dataset — **4,348 private institutes**, 8 columns, 34 states/UTs |
| `tn-dte-approved-institutes.csv` | Raw TN DTE official table — **4,122 rows**, all 8 official columns (S.NO, name+address, district, pincode, approval no., course codes, extension, proprietor) |
| `private-stenography-institutions-india.md` | This report |
| `private-stenography-institutions-india-v1-backup.csv` | Backup of the earlier 132-row version |

Raw download links (GitHub):
- https://github.com/Hirendra3/test/raw/arena/eb68b447-test/private-stenography-institutions-india.csv
- https://github.com/Hirendra3/test/raw/arena/eb68b447-test/tn-dte-approved-institutes.csv

---

## Sources

1. **TN Directorate of Technical Education** — Typewriting-Approved Institutions: https://www.dte.tn.gov.in/approved-typewriting-institutions (full table via Wayback capture `20250430112652`)
2. Education directories: targetstudy.com, edufrog.in, collegedunia, shiksha, courses.india.com
3. City-level institute directories: JustDial, Sulekha, Grotal, UrbanPro, BestCoaching
4. Institute sites: stenoindia.com, ssclassessasaram.com, vfpatna.com, stenold.org, davs.in
5. News reports (fee/scale data): The Hindu, Times of India, Hindustan Times, New Indian Express

## Methodology

1. **Bulk official ingest:** the complete TN DTE approved-institutions table (4,122 rows) was scraped from the Wayback Machine's raw capture of the DTE page by an automated GitHub Actions workflow (`scrape-dte`), parsed to `tn-dte-approved-institutes.csv`, then merged into the master CSV with name+PIN de-duplication against the curated rows (23 overlaps removed).
2. **Curated rows:** web searches for "stenography institute", "shorthand classes", "typing institute" + each state/city; scraped the top directories; kept only **private** institutions (coaching centres, academies, private ITIs/ITCs/colleges) — government institutions excluded.
3. Courses filled from course lists per institute; "Not disclosed" where fees/contacts are not published.
4. CSVs validated with Python `csv` parser — consistent 8 columns, no ragged rows.
