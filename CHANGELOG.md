# Changelog

All notable changes to this toolkit are documented here. Dates use ISO format (YYYY-MM-DD), Asia/Shanghai.

## 2026-12-01

### Added
- README section **"China trademark search: free checks and limits"** — targets the high-intent query cluster around *china trademark search / CNIPA search / trademark check China*, which the repo previously addressed only in passing. Sets out the three free checks (CNIPA 商标查询 on sbj.cnipa.gov.cn, WIPO Madrid Monitor for international registrations designating China, and the repo's risk self-check), then states plainly what a free search cannot establish: unregistered prior use, copyright/design rights, unpublished bad-faith filings, and how an examiner weighs similarity of meaning, appearance and pronunciation. Adds the two checks foreign applicants most often skip — the **中文 name plus pinyin/transliteration variants**, and the **classes that carry revenue** (35 retail, 9 software, 3/5 cosmetics and supplements, 30/32 food), since identical marks can coexist in unrelated classes. Table of contents updated.

### Changed
- Repository **description** rewritten to lead with the terms buyers actually search (`China trademark registration`, `CNIPA`, `45 Nice classes`, `fees`, `search`) instead of a generic "open-source toolkit" opening.
- Repository **topics** extended from 15 to 19: added `nice-classification`, `trademark-fees`, `china-trademark-search`, `wipo-madrid`.

### Official figures
- No fee, deadline or classification change is asserted in this entry; the fee and timeline figures remain those verified on 2026-11-30 (online filing CNY 270 per class, 6–9 month smooth timeline, 15-day refusal review, 3-month opposition window shortening to 2 months for publications from 1 Jan 2027, 10-year term, 3-year non-use cancellation). Search-portal behaviour described here is procedural, not a fee statement.

## 2026-11-30

### Added
- README **FAQ #21** — "CNIPA sent me a 补正 (correction) notice — what is the deadline, and what happens if I miss it?" The one formality step most foreign applicants meet and least understand: a 补正 is **not** a refusal and has **no review route**. Sets out the **30-day** period from receipt under **Regulations for the Implementation of the Trademark Law Art. 18** (2014 regulations still in force), with no statutory extension; the **retained filing date** if corrected in time versus **non-acceptance (不予受理)** if late or corrected off-spec — i.e. a dead file and a fresh filing date, with Paris priority re-claimable only inside the remaining 6-month window (FAQ 17); what "receipt" means under electronic service (count from the date served into the online system, not the day the PDF is forwarded); the absence of a separate official fee; Art. 11's exclusion of the correction period from the examination time limits (legally not "late", practically weeks added to the 6–9 month range); the usual triggers (non-standard goods wording, specimen defects, name/address mismatch, POA gaps, priority-detail mismatches — cross-linked to FAQs 16/18/19/17); the ordered response procedure (read the specified content, correct strictly to it, return through the online system, keep the receipt, do not re-file "to be safe"); the contrast with 驳回 (15-day review); and the separate **Madrid** channel, where irregularities arrive as a WIPO 不规范通知 answered through CNIPA's online function opened **16 December 2025**.
- `guides/03` — new section **"1.1 The 补正 notice is a 30-day hard stop"** and the decision-type table corrected: the correction row previously read "short fixed period stated in the notice" and now states **30 days from receipt (Regulations Art. 18), late/non-compliant = application not accepted and filing date lost**.
- `datasets/official-fees-and-timeline.md` — the formality-examination row now records the **30-day 补正 deadline** and the consequence of missing it, so the timeline dataset no longer implies corrections are open-ended.

### Official figures
- Checked CNIPA / China Trademark Office notices for the week 24–30 November 2026. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), renewal 450/500 with grace surcharge 225/250, refusal review 675/750, opposition 450/500, non-use cancellation 450/500, assignment 450/500, licence recordal 135/150, change recordal 0 online / 150 paper, collective and certification marks 1350/1500 — all still matching the SHBJ fee-schedule page (last published 9 October 2026). Smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation.
- The sbj.cnipa.gov.cn notice board still shows **no new notice since 19 October 2026** (the quarterly update to acceptable item names outside the 区分表). CNIPA's own site items dated 24–27 November 2026 concern patent-agency representation, the geographic-indication 15th Five-Year Plan, the IP yearbook and statistics — nothing touching trademark fees, deadlines, examination rules or classification.
- Nice: **NCL(13-2026)** remains the edition applying to filings on/after 1 January 2026. WIPO published the **advance version of NCL(13-2027)** on 5 June 2026 (and the official Spanish version on 3 September 2026); CNIPA has **not** yet issued its enabling notice for the 2027 text — last year's equivalent notice for the 2026 text came on **26 December 2025**, so the 13-2027 adaptation of the Chinese 区分表 should be expected in late December 2026. Filings made now should use the 13-2026 wording.
- The two CNIPA draft implementing documents (trademark business-handling measures + revised Examination and Adjudication Guidelines) closed public comment on **12 November 2026**; **no final text has been issued**, so the transitional rules in FAQ 15 / Guide 05 remain draft.

## 2026-11-23

### Added
- README **FAQ #20** — "I bought back (or want to sell) a Chinese trademark — how does the assignment work, and does a license have to be recorded?" Covers the joint assignor–assignee filing and written agreement; the mandatory bundling of identical/similar marks (plus Madrid designations extending to China, concluded pending applications, and all classes of a one-mark-multi-class registration); transmission routes (inheritance / merger / restructuring / court judgment); rights passing on CNIPA publication; recordal effect against bona fide third parties; assignment fee CNY 450 online / 500 paper per class; the foreign-assignee mainland document recipient; license recordal mechanics (CNY 135 online / 150 paper per class, one licensee per filing, renewed contract or new licensee refiles and refrees); and due diligence before buying back a squatted mark. Links to the assignment & license recordal checker and the licence recordal checker on the tools site.
- `datasets/official-fees-and-timeline.md` — split the vague change/assignment/license row into explicit per-class fees: assignment 450/500, license recordal 135/150, change recordal 0 online / 150 paper.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. The sbj.cnipa.gov.cn notice board shows **no new notice since 19 October 2026**. The two CNIPA draft implementing documents (business-handling measures + revised Examination and Adjudication Guidelines) closed public comment on **12 November 2026**; **no final text has been issued yet**, so the transitional rules described in FAQ 15 / Guide 05 remain draft. Nice: NCL(13-2026) continues to apply to filings on/after 1 Jan 2026; NCL(13-2027) enters force internationally on 1 Jan 2027 — watch for CNIPA's late-December notice adapting the Chinese Similar Goods and Services Classification Table.

## 2026-11-16

### Added
- README **FAQ #19** — "What documents does a foreign company or individual need to file a Chinese trademark — and does the business license need notarization or an apostille?" Covers the core foreign-applicant file: identity document, bilingual name/address consistency, POA (nationality, scope, signature/seal), mark specimen and CNIPA-standard class list, the three authentication routes (notarization + consular legalization / apostille / reciprocity exemption), the HK–Macao–Taiwan mainland transmission channel, sealed certified Chinese translation, and the Paris priority document; links to the required-documents checklist and the POA/notarization notes template.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. NCL(13-2026) continues to apply. The two CNIPA draft implementing documents (business-handling measures + revised Examination and Adjudication Guidelines) closed public comment on **12 November 2026**; no final text has been issued yet, so the transitional rules described in FAQ 15 / Guide 05 remain draft.

## 2026-11-09

### Added
- README **FAQ #18** — "Should I file my logo in black and white or in colour? (And can I change the colour later?)" Answers a question asked on almost every foreign filing and not previously covered: CNIPA's own published reply states that a **black-and-white** specimen means **no colour is claimed**, so colour **may be changed later** (broader, more flexible scope), while a **colour** specimen deems colour **designated**, so colour **cannot be changed later** and the right is tied to that colour scheme. Sets out the **Art. 13 Regulations for the Implementation of the Trademark Law** basis (colour-combination marks require a coloured reproduction plus a written statement; no-colour marks are filed in black and white), the three-way choice (black and white / colour / colour-combination mark), when a separate colour filing is genuinely needed, why black and white is **not** a shield that creates rights in every colour, the limit that **only colour may vary** (wording, device structure and proportions must stay within the registered identity or a non-use attack follows), and how the same logic applies to **Madrid designations of China** (the international reproduction's colour carries through). Also notes the official fee is **CNY 270 per class either way**, so the cost of choosing wrong is a second filing plus 6–9 months, not a higher fee today.
- `guides/02` — new section **"4.1 Black-and-white vs colour: decide before you file"** with a comparison table (colour claim / can colour change / practical effect), the CNIPA wording for both scenarios, and the baseline recommendation (file Latin + Chinese marks in black and white, add colour versions only where commercially essential).
- `templates/required-documents-checklist.md` — the mark section now records the **black-and-white vs colour decision** in the instruction letter, with the consequence of each option spelled out and the written-statement requirement for colour-combination marks.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. NCL(13-2026) continues to apply. The China Trademark Network notice board shows **no new notice since 19 October 2026**. Two dated items worth noting: (a) CNIPA published the **《专利和商标审查"十五五"规划》 (Patent and Trademark Examination 15th Five-Year Plan) on 3 November 2026** — a policy document setting 2030 goals for examination quality and efficiency; it does **not** change fees, deadlines or filing practice; (b) the public-comment period on CNIPA's two draft implementing documents (business-handling measures + revised Examination and Adjudication Guidelines) **closes 12 November 2026**, so final texts remain pending and the transitional rules described in FAQ 15 / Guide 05 are still draft.

## 2026-11-02

### Added
- README **FAQ #17** — "I already filed the same mark in my home country (or another country) — can I claim Paris Convention priority in China?" Covers the **6-month Paris window** (Art. 4) and the two **Trademark Law Art. 25** mechanics that wipe priority out: (a) the priority declaration must be made **on the CNIPA application form at filing** — home country, home application number, home filing date — and **cannot be added later**; (b) an official **certified copy** of the home filing must be filed **within 3 months of the China filing date**. Explains the effect (China application back-dated to the earlier home date for overcoming later conflicting filings), what to do if the window has already closed (do not tick the box), and points readers to the free [priority-claim deadline calculator](https://huaqingip.com/china-ip-tools/priority-claim-calculator.html). This is the single most common mistake foreign applicants make, and directly answers the questions raised by a Latin-American client filing Class 32 bottled-water marks in October 2026.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. The two CNIPA draft administrative documents (business-handling measures + examination guidelines, opened 28 September 2026) remain in public comment until **12 November 2026**; the SPC draft judicial interpretations comment period closed 28 October 2026 — final versions not yet issued.

## 2026-10-26

### Added
- README **FAQ #16** — "My product isn't listed in the Nice Classification / 区分表 — can I write my own goods description?" Covers the CNIPA rule that custom (outside-区分表) item names are allowed only when they follow the Nice/区分表 classification principles and are specific enough to distinguish the item from other classes/similar groups; explains the quarterly updated **"acceptable item names outside the 区分表"** list (latest notice **19 October 2026**, queryable inside the China Trademark Network portal and online filing system); warns that vague terms draw a 补正 / refusal, that the official fee covers only 10 items per class (CNY 27/30 each extra), and that an over-broad list can itself be flagged as a bad-faith / non-use-intent filing under the 2026 Law.
- `datasets/nice-classification-45-classes-en-zh.md` — new section **"Items outside the 区分表 (custom product descriptions)"** with the two wording requirements, the quarterly-list query location, the 10-item fee rule and the bad-faith warning.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week. **No change** to official fees or deadlines: online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shortening to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. NCL(13-2026) continues to apply. The only new notice this week (**19 October 2026**) is the routine quarterly update of the "acceptable item names outside the 区分表" list — it does not change fees or deadlines.

## 2026-10-19

### Added
- README **FAQ #15** — "I filed under the 2019 Law but my case is decided after 1 January 2027 — which rules apply?" Covers the two **CNIPA administrative** documents opened for public comment on **28 September 2026** (feedback due **12 November 2026**): the draft **business-handling measures (ten articles)** on old-vs-new Law transition, cross-over application/decision cases, dynamic (motion/multimedia) marks, and the bridging clause for the current implementing regulations; and the revised **Trademark Examination and Adjudication Guidelines** (bad-faith/non-use filings, distinctiveness, well-known-mark standards). Distinguishes them from the SPC's two draft judicial interpretations (14 September, comments to 28 October) that govern court cases.
- `guides/05` — new section **"The administrative side: CNIPA's own transition measures"** laying out the full three-layer transition stack (Law → SPC interpretations → CNIPA measures/guidelines), with the dynamic-mark filing point and the comment deadlines; added a checklist item and the two CNIPA source URLs.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week (including the fee-payment guide page refreshed 9 October 2026): **no change** to official fees or deadlines. Online filing fee remains **CNY 270 / 300 paper** per class (first 10 items; CNY 27/30 each extra), smooth timeline 6–9 months, 15-day refusal review, 3-month opposition window (shrinking to 2 months for publications from 1 Jan 2027 under the new Law), 10-year term, 3-year non-use cancellation. NCL(13-2026) continues to apply.

## 2026-10-12

### Corrected (important)
- **Removed the incorrect "fifth-year statement of use" claim.** Verification against the final enacted Trademark Law (full text on CNIPA/NPC, adopted 26 June 2026) and Mayer Brown's August 2026 analysis confirms the periodic post-registration statement-of-use (about the fifth year) appeared only in the **draft and was NOT adopted**. Corrected this in README FAQ #11, `guides/04` (section 2 + transition table), `guides/05`, and `datasets/official-fees-and-timeline.md`.
- Stated the rule that actually survived: third-party 3-year non-use cancellation remains (Art. 57), CNIPA gains **ex officio** power to cancel 3-year-unused/generic marks (Art. 57), and **online use counts as genuine use** (Art. 2).

### Added
- README **FAQ #14** — "Does the 2027 Law require a five-year statement of use?" (No; explains the draft-vs-final distinction and what use evidence to keep), noting that online posts/exam videos citing the five-year rule are quoting the draft.
- Mayer Brown (Aug 2026) added as an authoritative English source in Guide 04.

### Official figures
- Checked CNIPA / China Trademark Office notices for the past week: **no change** to fees or deadlines. Nice Classification NCL(13-2026) has applied since 1 Jan 2026 (NCL13-2027 is advance-published only); official filing fee remains **CNY 270 online / 300 paper** per class, smooth timeline 6-9 months, 15-day refusal review, 10-year term, 3-year non-use cancellation.

## 2026-10-05

### Added
- README **FAQ #13** on what happens when the renewal deadline is missed: the 12-month pre-expiry window, the **6-month grace period** with its late surcharge, and cancellation (no reinstatement) once grace ends; clarifies renewal is charged per class and the new term runs from the day after the original expiry regardless of when filed.
- Specified the renewal **late surcharge in grace — CNY 225 online / 250 paper per class** — in `datasets/official-fees-and-timeline.md` (previously only noted as "surcharge"), sourced from CNIPA Q&A replies.

### Official figures
- Checked CNIPA/China Trademark Office notices for the past week: **no change** to fees or procedural deadlines. Latest CNIPA Q&A (7 July 2026) still states filing fee **CNY 270 online / 300 paper** per class (first 10 items; CNY 27/30 each extra); renewal **CNY 450 / 500** with the grace surcharge above. The amended Trademark Law still takes effect **1 January 2027**.

## 2026-09-28

### Added
- New guide **`guides/05-2027-trademark-law-transition-rules.md`** — how the 2026→2027 switchover is handled, based on the SPC's two **draft** interpretations released for public comment on 14 September 2026 (comments close 28 October 2026). Key rule: the opposition window is fixed by the **preliminary-approval publication date** — **3 months** for marks published before 1 Jan 2027, **2 months** from that date; whether an invalidation is time-barred uses the law in force on the registration publication date; court cases not yet concluded at the switchover are assessed under the new provisions. Also covers use-recognition (minor differences still count; mere assignment/listing does not) and copyright-in-a-logo evidence.
- README **FAQ #12** on whether a mark published around the switchover has a 3- or 2-month opposition window, plus a Guide 05 link in the contents.

### Official figures
- Confirmed **no change** to official fees: the latest CNIPA Q&A (7 July 2026) still states CNY **270 online / 300 paper** per class (first 10 items; CNY 27/30 per extra item).

## 2026-09-21

### Added
- New guide **`guides/04-china-trademark-law-2026-amendment.md`** — the revised Trademark Law adopted 26 June 2026 and effective **1 January 2027** (first full revision since 1983; 9 chapters / 87 articles). Covers the five changes that matter to foreign applicants: opposition window **3 → 2 months**, new ~5-year use declaration, refusal of no-use-intent/hoarding filings, CNY 100,000 bad-faith fines, and stronger well-known-mark protection, with a 2026→2027 transition checklist and official sources.
- README **FAQ #11** on the 2026 amendment, and a Guide 04 link in "What's inside".

### Changed
- `datasets/official-fees-and-timeline.md`: filled in exact online/paper official fees (renewal 450/500, opposition 450/500, refusal review & invalidation 675/750, non-use cancellation 450/500) confirmed against 2026 CNIPA Q&A; flagged the opposition window as 3 months now / 2 months from 1 Jan 2027; added the new ~5-year use declaration row.
- `datasets/nice-classification-45-classes-en-zh.md`: aligned headings note to the **Nice Classification 13th edition (2026 text)**, applied by CNIPA since 1 January 2026.

### Notes
- No change to core filing fees this week (online CNY 270/class, first 10 items; CNY 27 per extra item). Figures re-verified against CNIPA's English fee page and 2026 official replies.

## 2026-09-15

### Added
- Initial public release.
- Bilingual (EN–中文) Nice Classification 45-class headings dataset.
- Official fees & end-to-end timeline dataset.
- Three plain-English guides: first-to-file risk, registration workflow, refusal/opposition response.
- Required-documents checklist and Power of Attorney / legalization notes.
- Zero-dependency browser tool: China Trademark Risk Self-Check.
- SEO pass on README: table of contents, 10-question FAQ targeting high-intent search queries, official references, badges.

### Notes
- Official figures (CNY 270/class online fee, 6–9 month timeline, 3-month opposition window, 15-day review window, 10-year term) should be re-verified against the latest CNIPA notices before relying on them for a filing.

## Maintenance policy

This repository is reviewed on a regular cadence:
- **Weekly:** check CNIPA announcements for fee/form/timeline changes; add or refine one FAQ/guide entry; update this file.
- **Monthly:** review repository traffic and search terms, expand the dataset, and cross-link related China-IP resources.

If you spot an outdated figure, please open an issue — corrections are very welcome.
