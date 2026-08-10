# Asset Map & Gap List

Audit of all three drives Salami supplied, as downloaded and inspected on 9 August 2026.

- E4E Media — https://drive.google.com/drive/folders/1JMIMXoRDiJOVlJPwDwyNt-BNr1jN8eAf
- KDA Media — https://drive.google.com/drive/folders/1OJASjpGAF2osCFlogdXwPfBTVnaILA5x
- Active Support and Care — https://drive.google.com/drive/folders/1UXqOhtXBDBX-IjDB_9V9HQyIS7kKtPZF

---

## 1. Inventory

### Motion assets — 2 items, both problematic

| Asset | Reality | Verdict |
|---|---|---|
| `E4E Media/Stakeholders Meeting/VIDEO_TS/VTS_01_1.VOB` | 1.07 GB DVD rip. Single static camera on a dark conference audience. Standard definition, interlaced. Sampled at 1:00, 5:00, 10:00, 15:00, 20:00 — the frame barely changes. | 3 sec of archive texture in Ch4. Nothing more. |
| `E4E Media/New Media/VID-20250223-WA0001–0023.mp4` | 23 clips, 848×480, 9–60 sec. **All of them are gilded furniture in a showroom.** Product catalogue footage. | 3 cuts × 1.5 sec in Ch3, on finished product. |

There is **no motion footage of a person being trained, a ceremony, a class, a care visit, or a facility tour** anywhere in the three drives.

### Stills — 86 total, resolution-limited

| Band | Count | Implication |
|---|---|---|
| ≥ 1080 px short side | 16 | Can go full-bleed |
| 683–960 px | 34 | Inset card, or full-bleed with mild upscale |
| < 680 px | 36 | **Archive card only** — framed inset on textured background |

Worst offenders, and they are the ones we most want:

| File | Short side |
|---|---|
| `Endi Ezengwa discussing report of Abia E4E Programme with Governor Okezie Ikpeazu.jpg` | 322 px |
| `NABTEB certificate to one of the graduates.jpg` | 324 px |
| `E4E Graduation3.jpg` | 343 px |
| `His Excellency, Rt. Hon. Ude Oko Chukwu Launching E4E Programme at B.T.C., Aba.jpg` | 346 px |
| `MR. NDUBUISI EZENGWA, THE DIRETOR GENERAL (E4E AGENCY)... JOB CENTRES CONSTRUCTION SITES.jpg` | 373 px |
| `PROVISIONAL APPROVAL TO E4E AGENCY AS A NSQ TRAINING.jpg` | 446 px |

**Highest-quality material in the whole library** is in the ASC folder — the `DSC_0044`–`DSC_0186` set (Aug 2018) and `DSC_0278`–`DSC_0525` (Nov–Dec 2021), 4–12 MB each. Ch5 should be visually the strongest chapter in the film, and Ch1 the weakest. Design the treatment around that asymmetry rather than fighting it.

### Documents — the narrative source material

| Document | Use |
|---|---|
| `E4E Profile.docx` | The CEO's "basic info to be developed". Objectives, activities, NABTEB results, graduation detail, Special Needs Centre, progression pathways. |
| `E4E Brochure (Edited Version).docx` | Overlaps the profile; has the funding-source list and quality-assurance detail. |
| `E4E General Data Report.docx` | **The only source with full demographics.** 36,221 youths, gender/age/education splits, trade-interest breakdown, 1,507 organisations by sector. All Ch4 numbers come from here. |
| `Abia State Education for Employment.pdf` | 40-page designed brochure, scanned — no extractable text, but it is the **house visual language**: use its palette and layout logic for the film's graphics so the documentary and the printed profile look like one family. |
| `ASC info.doc` | **The most important document in all three drives.** The Banjul origin story in the founder's own words — music therapy, the four women, the bungalow, Onefold Ministries, the 2003 departure for the UK. Chapters 0 and 1 are built almost entirely from this. |
| `Active Support and Care PROFILE-1.docx` | ASC today: floating support, ESUT partnership, PISCCA/Kiara Care, registrations, memberships. |
| `KDA Company Profile.doc` / `.pdf` | Kiara De-Luke and LDL detail for Ch3. |

---

## 2. Chapter-by-chapter coverage

| Ch | Subject | Have | Need |
|---|---|---|---|
| 0 | Cold open, Banjul | Nothing | Stock: Banjul street, hospital corridor |
| 1 | Banjul 2000, Body & Mind | Nothing visual; full written account | Stock Gambia; shoot hands-on-keyboard; animated map |
| 2 | London, KC, ADB, World Bank | `Workshop with training providers 1–4`, `Educational Institutions 1–2` | Stock London; timeline + map graphics; **no Singapore imagery exists** |
| 3 | Innoson Kiara, Kiara De-Luke, LDL | Strong — buses, KDA trainees, LDL production floor, furniture clips | Better hands-at-work stills; academy exteriors |
| 4 | E4E with ABSG | Strongest archive coverage — launch, flag-off, ICT training, graduation, NABTEB, Dangote, Special Needs, dignitaries | Resolution remediation; consent check on Special Needs images |
| 5 | ASC today | Best-quality stills in the library | Kiara Care App screen capture; Body & Mind exterior; consent review |
| 6 | The group | Nothing for Agroprompta, Priscilla Davis, Kiara Personnel, Kiara Gambia | Animated group diagram; one establishing image per company |
| 7 | Abia forward plan | Nothing | Williams' text; closing portrait from the shoot |

**Three of seven chapters (0, 1, 6) currently have no proprietary imagery at all.**

---

## 3. Remediation on what we already have

1. **Upscale before edit, not during.** Run the sub-680 px set through Topaz Photo AI or Real-ESRGAN at 2–4×. This buys enough to sit inside a card at 1080; it does not buy full-bleed. Anyone who tells you AI upscaling recovers detail from a 322-pixel JPEG is selling something.
2. **Colour-match the eras.** 2015 images, 2018 images and 2025 images are three different cameras and three different white balances. Grade to one look or the film reads as a folder, not a film.
3. **De-interlace and de-noise the VOB** (`yadif` + `hqdn3d`) before it goes anywhere near the timeline.
4. **Rename everything to a scheme** — `CH4_2015-09-16_E4E-launch_BTC-Aba_01.jpg`. Eighty-six files with names like `IMG-20250223-WA0031.jpg` will cost more hours in the edit than the renaming does.

---

## 4. Pickup shoot — one day, and the film depends on it

Everything here is achievable in a single day across Umuahia and Aba with one operator, a gimbal and a drone. Shoot 4K so the edit can reframe and push in without loss — this footage has to carry the chapters our archive cannot.

**Priority 1 — the film does not work without these**
1. Hands. Welding, sewing, sanding, a keyboard, a laptop, a certificate being held. Slow, shallow depth of field. This is the connective tissue of every chapter.
2. Faces. Ten trainees, ten seconds each, looking into the lens, not speaking. Cut across all seven chapters.
3. One academy exterior with signage, drone rise. Establishes that these are real places.
4. Kiara Care App: screen recording of profiling a client, plus a health worker holding the phone in a rural clinic.
5. A closing portrait — one trainee finishing a piece of work, then looking up.

**Priority 2**
6. Body & Mind Centre, Umuahia — exterior and a treated interior.
7. LDL production floor in motion: the saw running, the frame being welded, the upholstery going on. We have stills of this and no movement.
8. Innoson Kiara workshop with a vehicle actually up on the bay.
9. One establishing shot each for Agroprompta and Priscilla Davis.

**Priority 3**
10. Two 30-second graduate testimonials — not for the master, but they make the ABSG and donor lifts far stronger.

**Stock to license** (do not scrape — this film will be shown to government and to donors): Banjul street 2000s, Gambian coastline, West African hospital corridor, London street 2000s, Lagos/Abuja establishing, aerial Nigeria.
