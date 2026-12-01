# China Trademark Toolkit — Register & Protect a Trademark in China (CNIPA) 🇨🇳™

**A free, open-source toolkit to register, search, classify and protect a trademark in mainland China (CNIPA / 国家知识产权局). Built for foreign brand owners, cross-border sellers (Amazon, Etsy, TikTok Shop, Tmall Global) and overseas IP lawyers who need a reliable China correspondent.** Search fees, the 45 Nice classes in Chinese, the full filing timeline, required documents, refusal/opposition response and a browser-based risk self-check — all in one place.

[![License: MIT (code) / CC BY 4.0 (content)](https://img.shields.io/badge/license-MIT%20%2F%20CC%20BY%204.0-blue)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Docs: English](https://img.shields.io/badge/docs-English-red.svg)](#frequently-asked-questions-faq)
[![Domain: China IP / CNIPA](https://img.shields.io/badge/domain-China%20IP%20%2F%20CNIPA-orange.svg)](#china-trademarks-at-a-glance)

> **China is a first-to-file jurisdiction.** Whoever files a trademark first usually owns it — regardless of who used the brand first. Many foreign brands only discover this after their name has already been registered by someone else (**trademark squatting / 抢注**). This repository helps you understand the rules, prepare the paperwork correctly, and know exactly when you must instruct a CNIPA-recorded Chinese trademark agent.

---

## 📑 Table of contents

- [Why this exists (read first)](#why-this-exists-read-this-first)
- [What's inside](#whats-inside)
- [China trademarks at a glance](#china-trademarks-at-a-glance)
- [China trademark search: free checks and limits](#china-trademark-search-free-checks-and-limits)
- [When you MUST instruct a Chinese agent](#when-you-must-instruct-a-chinese-agent)
- [Quick start](#quick-start)
- [Frequently asked questions (FAQ)](#frequently-asked-questions-faq)
- [Need hands-on help from a recorded Chinese agency](#need-hands-on-help-from-a-cnipa-recorded-chinese-agency)
- [Official references](#official-references)
- [Disclaimer](#disclaimer)
- [License & citation](#license--citation)
- [Changelog](#changelog)

---

## 📌 Why this exists (read this first)

- **First-to-file, not first-to-use.** Unlike the US (use-based) or the EU (use required to keep rights), China grants rights primarily to the first applicant. See **[Guide 01 →](guides/01-why-china-first-to-file-matters.md)**.
- **Foreign applicants without a residence/business address in China are legally required to file through a locally-recorded trademark agent.** You cannot self-file directly with CNIPA from abroad.
- The Nice Classification in China uses **45 classes with Chinese standard goods/services items**; descriptions accepted by the USPTO/EUIPO are frequently rejected in China.
- Squatting, incomplete class coverage and mismatched translated/transliterated names are the three most common — and most costly — mistakes.

## 📂 What's inside

| Folder | Contents |
|---|---|
| [`guides/`](guides/) | Plain-English guides: first-to-file risk, the full registration workflow, responding to refusals / oppositions, the **[2026 Trademark Law amendment (effective 1 Jan 2027)](guides/04-china-trademark-law-2026-amendment.md)** and the **[2026→2027 transition rules](guides/05-2027-trademark-law-transition-rules.md)** |
| [`datasets/`](datasets/) | Bilingual (EN–中文) Nice Classification 45-class headings, official fees and an end-to-end timeline |
| [`templates/`](templates/) | Required-documents checklist + Power of Attorney / notarization & legalization notes |
| [`tools/`](tools/) | Zero-dependency browser tools: **China Trademark Risk Self-Check** + **China Trademark Fee Calculator** |

## ⏱️ China trademarks at a glance

| Item | Fact (verify against the latest CNIPA notices) |
|---|---|
| Governing body | CNIPA — China National Intellectual Property Administration (国家知识产权局) |
| Principle | **First-to-file** |
| Classes | 45 (Nice Classification, Chinese standard items) |
| Official filing fee (online) | **CNY 270 per class** for the first 10 goods/services items (~USD 37); extra items charged per item |
| Smooth total timeline | Typically **6–9 months** (acceptance notice ≈ 1 month → examination → 3-month publication/opposition → registration) |
| Opposition window | **3 months** after preliminary publication |
| Refusal review | Apply within **15 days**; review generally decided in ~9 months |
| Term of protection | **10 years**, renewable indefinitely (renew within 12 months before expiry + 6-month grace) |
| Non-use cancellation | A registration becomes vulnerable to a "cancel for non-use" after **3 consecutive years** without use |
| Foreign filer | **Must use a CNIPA-recorded Chinese agent** if no local residence/establishment |
| International route | Madrid Protocol designating China (a Chinese agent is still required for the China-phase response) |

## 🔎 China trademark search: free checks and limits

Before you spend money on a filing, run three free checks. None of them is a formal clearance opinion, but together they catch the mistakes that cost the most.

| Check | Where | What it tells you |
|---|---|---|
| Identical / similar marks already filed in China | CNIPA's official **商标查询** (trademark search) on [sbj.cnipa.gov.cn](https://sbj.cnipa.gov.cn/) | Whether the same or a confusingly similar mark is already applied for or registered in the class you want. The interface is Chinese-only and class-based; recent filings can take time to appear. |
| International registrations designating China | [WIPO Madrid Monitor](https://www3.wipo.int/madrid/monitor/en/) | Whether a Madrid registration already covers China — useful before you file nationally or add a later designation. |
| Your own exposure score | [Risk self-check](tools/trademark-risk-self-check.html) in this repo | A quick structured read on squatting risk, class coverage and name mismatch (English vs 中文). |

**What a free search will not tell you.** A clean result is not a clearance. The database does not show unregistered prior use, copyright or design rights, bad-faith filings that are not yet published, or how an examiner will weigh similarity in meaning, appearance and pronunciation between an English mark and a Chinese one. Similarity in China is assessed as a whole — a different spelling can still be confusing if the Chinese name or pronunciation is close.

**Check the Chinese side, not just the Latin one.** File and search the **中文 name** and the **pinyin / transliteration** variants you actually use on packaging, marketplaces and social media. A mark that is clear in English is routinely blocked by a similar Chinese-character mark in the same class, and the reverse is equally common.

**Check the classes that carry your revenue.** Identical marks can coexist in unrelated classes, so a clean result in class 25 says nothing about class 35 (retail/store services), 9 (software and apps), 3/5 (cosmetics and supplements) or 30/32 (food and beverages). List every class you sell in now and plan to sell in within three years, then search each one.

## 🧑‍💼 When you MUST instruct a Chinese agent

1. You are a foreign person/company **without a residence or business premises in China** — mandatory by law for filing.
2. You received a **CNIPA refusal / office action** on a Madrid designation of China — the response must be handled in Chinese through a local agent.
3. You need to **oppose, cancel (non-use invalidation), renew, record a change/assignment/license**, or file an infringement complaint on a Chinese platform (Tmall / Douyin / Pinduoduo / 1688).
4. Your foreign business registration documents need **Chinese translation and, depending on the situation, notarization + consular legalization / apostille**.

## 🚀 Quick start

1. Open [`tools/trademark-risk-self-check.html`](tools/trademark-risk-self-check.html) in a browser and score your exposure.
2. Read [Guide 01](guides/01-why-china-first-to-file-matters.md) and [Guide 02](guides/02-how-to-register-a-trademark-in-china.md).
3. Use the [`templates/required-documents-checklist.md`](templates/required-documents-checklist.md) to gather paperwork.
4. Pick classes from [`datasets/nice-classification-45-classes-en-zh.md`](datasets/nice-classification-45-classes-en-zh.md).

## 🩺 Free tool: China Trademark Risk Self-Check

A zero-dependency, single-file tool — **runs entirely in your browser, no sign-up, no data leaves your page**. Answer 10 yes/no questions and instantly see your first-to-file / squatting exposure with concrete next steps.

[**▶ Open the self-check now**](tools/trademark-risk-self-check.html)

<p align="center">
  <img src="docs/screenshots/risk-check-desktop.jpg" alt="China Trademark Risk Self-Check tool — desktop view showing risk score and advice" width="92%">
  <br><sub>Desktop · scores your exposure and tells you exactly what to do next</sub>
</p>

<p align="center">
  <img src="docs/screenshots/risk-check-mobile.jpg" alt="China Trademark Risk Self-Check tool — mobile view" width="34%">
  <br><sub>Mobile · works offline once downloaded</sub>
</p>

## 💰 Free tool: China Trademark Fee Calculator

Pick your classes and items to instantly estimate **CNIPA official fees (CNY + USD)**, typical foreign-applicant agency fees and your all-in budget — including extra items beyond the 10 included per class and foreign paperwork.

[**▶ Open the fee calculator**](tools/trademark-fee-calculator.html)

<p align="center">
  <img src="docs/screenshots/fee-calculator-desktop.jpg" alt="China Trademark Fee Calculator — official fee, agency fee range and total budget in USD" width="92%">
</p>

### More free browser tools

**[▶ Open the full China IP toolbox](https://huaqingip.com/china-ip-tools/)** — also includes the **Nice Class Picker (45 classes, EN–中文)** and the **Filing Timeline & Deadline Calculator**. No sign-up, runs in your browser.

## 📚 Explore the full China IP toolkit

| Repository | What it covers |
|---|---|
| **[china-trademark-toolkit](https://github.com/fangwenhe/china-trademark-toolkit)** | Registration, search, fees, classes, refusal response, risk tool (you are here) |
| **[china-ip-enforcement](https://github.com/fangwenhe/china-ip-enforcement)** | Opposition, invalidation, 撤三, platform takedowns, Amazon Brand Registry China |
| **[china-copyright-registration](https://github.com/fangwenhe/china-copyright-registration)** | Works & software copyright (软著) registration, checklists, POA template |
| **[awesome-china-ip](https://github.com/fangwenhe/awesome-china-ip)** | Curated hub: official portals, search tools, glossary, machine-readable datasets |

## ❓ Frequently asked questions (FAQ)

**1. Can a foreigner or foreign company own a Chinese trademark without a Chinese company?**
Yes — a foreign person or entity can be the trademark owner. You do not need a Chinese subsidiary to *own* the mark, but if you have no residence or business address in China, the *application must be submitted through a CNIPA-recorded Chinese trademark agent*.

**2. How much does a Chinese trademark cost?**
The official online fee is **CNY 270 per class** for the first 10 items, plus the agent's professional fee. Madrid designating China has a separate WIPO/CNIPA fee schedule. Always confirm current fees against the latest CNIPA notice.

**3. How long does registration take in China?**
A smooth, unopposed application typically takes **6–9 months**: ~1 month to acceptance, substantive examination, then a 3-month publication/opposition period before the certificate issues.

**4. Is my US, EU or UK trademark valid in China?**
No. Trademark rights are **territorial**. A USPTO/EUIPO/UKIPO registration does not protect you in mainland China; you must file a Chinese national application (or designate China through Madrid). Hong Kong, Macao and Taiwan are also separate systems.

**5. Why should I also register the Chinese-character / transliterated version of my brand?**
Chinese consumers and platforms overwhelmingly use Chinese names. If you do not register your brand's Chinese translation or transliteration (e.g. a phonetic and a meaning-based name), a third party often will — and may block your store, listings or customs clearance. Plan both the Latin and Chinese marks.

**6. What is the difference between a national Chinese filing and Madrid designating China?**
A national filing is filed directly in Chinese through a local agent and is usually faster and more controllable. Madrid designating China extends an existing home application/registration and is administratively convenient for multi-country filings, but any China-phase refusal, opposition or renewal still requires a Chinese agent to respond locally in Chinese.

**7. Someone squatted my brand in China — what can I do?**
Depending on the stage: (a) file an **opposition within the 3-month publication window**; (b) after registration, seek **invalidation** (within statutory periods, e.g. within 5 years of registration, longer for well-known marks/bad faith); (c) file a **non-use cancellation** if the mark has been unused for 3 years; (d) negotiate an assignment/buy-back; or (e) rely on well-known-mark recognition. Early monitoring is far cheaper than any cure.

**8. Which Nice classes should an Amazon / TikTok Shop / Tmall Global seller cover?**
At minimum cover the class of your actual goods, plus closely-related classes and the key retail-class (Class 35) where relevant, because Chinese squatters commonly register in adjacent classes. Map every product to the **Chinese standard item wording**, not the USPTO wording — see the 45-class dataset.

**9. I received a refusal / office action — what is the deadline?**
You generally have **15 days** from receipt to request a review of adjudication (驳回复审). Missing it is fatal, and the response must be drafted in Chinese with evidence — this is a core job for a local agent.

**10. How long does a Chinese trademark last, and how do I keep it alive?**
**10 years**, renewable indefinitely. Renew in the 12 months before expiry (with a 6-month grace period carrying a surcharge). Also keep genuine-use evidence, because a mark unused for 3 consecutive years can be cancelled by a third party.

**11. What changes under the amended Trademark Law that takes effect 1 January 2027?**
The revised Law (adopted 26 June 2026, the first full revision since 1983) **shortens the opposition window from 3 months to 2 months**, allows refusal of applications with **no genuine use intent that clearly exceed normal business needs** (Art. 19), fines bad-faith filing up to CNY 100,000 (Art. 54), empowers CNIPA to cancel 3-year-unused or generic marks **ex officio** (Art. 57), confirms that **online use counts as genuine use** (Art. 2), and strengthens well-known-mark protection. A draft five-year post-registration "statement of use" was **not adopted** (see FAQ 14). Marks registered before the effective date remain valid. Until 31 December 2026 the current 3-month window still applies. See **[Guide 04 →](guides/04-china-trademark-law-2026-amendment.md)**.

**12. My mark is published around the January 2027 switchover — is my opposition window 3 months or 2 months?**
Under the SPC's **draft** temporal-application rules (published 14 September 2026, open for comment until 28 October 2026), the period depends on the **preliminary-approval publication date**: marks published **before 1 January 2027** keep the **three-month** window under the 2019 Law; marks published **on or after 1 January 2027** have the new **two-month** window. Whether an invalidation is time-barred is judged by the law in force on the registration publication date, and court cases not yet concluded at the switchover are assessed under the new provisions. These rules remain in draft and may change. See **[Guide 05 →](guides/05-2027-trademark-law-transition-rules.md)**.

**13. I missed my renewal deadline — can I still save the mark, and what does it cost?**
It depends how long ago it expired. (a) File in the **12 months before** expiry for the standard fee (**CNY 450 online / 500 paper per class**). (b) If that window passed, you have a **6-month grace period** after expiry, but you pay the renewal fee **plus a late surcharge of CNY 225 online / 250 paper per class**. (c) Once the grace period ends, CNIPA **cancels the registration and it cannot be reinstated** — there is no further remedy; you must file a brand-new application (new filing date, fresh examination, and a real risk that a squatter filed first). Renewal is charged **per class, not per goods item**, and even a grace-period renewal's new 10-year term runs from the day after the *original* expiry, so filing late does not add months. Diarise the deadline and keep current-use evidence in case a non-use cancellation is filed in the meantime.

**14. Does the 2027 Law require a five-year "statement of use" for my Chinese registration?**
**No.** An earlier *draft* of the amendment included a periodic, affirmative post-registration statement of use (around the fifth year), but that proposal was **dropped from the final Law adopted on 26 June 2026** — there is no five-year form to file. What did survive is the use regime: any party can still cancel a mark unused for **3 consecutive years** (non-use cancellation, Art. 57), and from 1 January 2027 CNIPA may also cancel such marks (and marks that have become generic) **on its own initiative (ex officio)**; use on e-commerce, digital ads and social media expressly counts as genuine use (Art. 2). So although no declaration is due in year five, you should keep a continuous, dated China-use evidence file to defend against cancellation. (Some online posts and exam-prep videos still describe the five-year rule — they are quoting the *draft*, not the enacted text.) See **[Guide 04 →](guides/04-china-trademark-law-2026-amendment.md)**.

**15. I filed under the 2019 Law but my case is decided after 1 January 2027 — which rules apply? (CNIPA's own transition measures, Sept 2026)**
On **28 September 2026** CNIPA opened two *administrative* implementing documents for public comment (feedback due **12 November 2026**): (1) the **"Measures for Handling Trademark Business upon Implementation of the Revised Trademark Law" (draft)** — ten articles covering **old-vs-new Law transition** plus the supporting rules for the amendment's changes, including how a case whose *application* pre-dates 2027 but whose *administrative decision* is made after that date is handled, the filing conditions for **motion/multimedia ("dynamic") marks**, and how the current implementing regulations continue to apply during the gap before new regulations issue; and (2) a revised **Trademark Examination and Adjudication Guidelines (draft)** that fleshes out the provisions most directly tied to the new Law (bad-faith/non-use filings, distinctiveness, well-known-mark standards). These are **distinct from the SPC's two draft judicial interpretations** (14 September 2026, comments due 28 October 2026), which govern *court* cases. All four documents remain in draft. Practical takeaway: filings and examination around the switchover are being given explicit transitional treatment, so a pending application will not be stranded — but the operative deadlines (opposition, review) follow the specific publication/filing dates set in the final measures. See **[Guide 05 →](guides/05-2027-trademark-law-transition-rules.md)**.

**16. My product isn't listed in the Nice Classification / 区分表 — can I write my own goods description?**
Partly yes, but China is far stricter than the USPTO about *wording*. You **may** list items outside the published Chinese "Similar Goods and Services Classification Table" (《类似商品和服务区分表》), provided the description (a) follows the classification principles of the **Nice edition and the 区分表 in force on your filing date**, and (b) is specific and precise enough to tell the item apart from other classes and similar groups — vague or over-broad terms ("consumer goods", "software", "beverages") draw a **补正 (formal correction)**, or even refusal. CNIPA publishes a **quarterly list of "acceptable item names outside the 区分表"**; the latest update was posted **19 October 2026**, and the list is queryable directly inside the China Trademark Network query portal and the online filing system — if your item is on that list, filing it is straightforward. Otherwise describe it concretely (what it is, what it does / what material it is made of), and remember the official fee covers only **10 items per class** (**CNY 27 online / 30 paper for each extra item**) — padding a long vague list wastes money and can itself be flagged as an over-broad / non-use-intent filing under the 2026 Law.

**17. I already filed the same mark in my home country (or another country) — can I claim Paris Convention priority in China?**
Usually **yes**, and it is worth doing whenever you have even one day of earlier filing — it costs no extra official fee and is your strongest shield against a squatter who filed in China between your home date and your China date. The rules, under **Paris Convention Art. 4** and **PRC Trademark Law Art. 25**:

- **Six-month window.** Your China application must be filed within **6 months** of the date of your *first* filing of the same mark in any Paris Convention country (not a later re-filing, not an intent-to-use application that has not yet been examined).
- **Declare priority on the form, at filing.** You must tick the priority box on the CNIPA application and state the **home country, the home application number, and the home filing date**. This declaration **cannot be added later** — if the China form goes in without it, you are treated as having waived priority, even if you are still inside the 6-month window. This is the single most common mistake foreign applicants make.
- **Submit the certified copy within 3 months.** Within **3 months of the China filing date**, you must file an official **certified copy** of the home-country application (issued by the home office, apostilled or legalised for countries that require it). Missing this 3-month window is also treated as a waiver of priority.
- **Effect if done correctly.** Your China application is back-dated to your earlier home filing date for the purpose of overcoming later conflicting filings.
- **What if the window has already closed?** You cannot claim priority. File on the actual China date and tell your agent **not** to tick the priority box — a false declaration creates its own administrative risk.

If you are unsure whether your home filing counts as the "first" one (e.g. you filed a U.S. intent-to-use application but have not yet used the mark, or you have a provisional application in another IP right), send your agent the home filing receipt and they will confirm before instructing CNIPA. A free **6-month / 3-month deadline calculator** lives in the [China IP tools site](https://huaqingip.com/china-ip-tools/priority-claim-calculator.html).

**18. Should I file my logo in black and white or in colour? (And can I change the colour later?)**

This is one of the most consequential choices in a China filing, because CNIPA treats the two as different kinds of right:

- **Black-and-white (no colour designated).** You file a black-and-white reproduction, which means **no colour is claimed**. CNIPA's own published answer is explicit: *"若申请时提交的商标图样为黑白的，后期使用可改变颜色"* — if the specimen filed is black and white, you **may change the colour when using the mark later**, and the registration is not confined to one colour. This is the broader, more flexible right and is what most brand owners should file.
- **Colour (colour designated by default).** If you file a colour reproduction, **colour is deemed designated** and, in CNIPA's words, *"后期使用不可改变颜色"* — you **cannot change the colour** afterwards. The registration is tied to the colour scheme as filed, which makes it weaker against a confusingly similar mark used in different colours.

The legal basis is **Art. 13 of the Regulations for the Implementation of the Trademark Law**: a colour-combination mark must be filed with a coloured reproduction plus a written statement, and a mark with **no colour designated** is filed as a **black-and-white** reproduction.

Practical guidance for foreign applicants and their counsel:

1. **Default to black and white** for the word/device logo, so you can re-colour it for packaging, campaigns and platform storefronts without losing protection. It also avoids a mismatch when your actual use colour drifts from the filed version.
2. **File a separate colour version only when colour is commercially essential** — e.g. colour is the brand's signature, the shape/word is weak and only the colour scheme distinguishes it, or you specifically need a **colour-combination mark** (色彩组合商标), which is a distinct category requiring a coloured specimen and a written statement.
3. **Black and white is not a magic shield.** It does not create separate rights in every colour, and in enforcement the court still weighs your **actual use**, the degree of similarity and likelihood of confusion. It also will not rescue a mark whose distinctiveness depends on colour.
4. **"Change the colour" is the only tolerated variation.** Keeping the mark's essential identity is still required — you may not alter the wording, the device structure or the proportions beyond immaterial differences, or you risk the registration being attacked for non-use of the registered form.
5. **Madrid designations follow the same logic.** China examines the reproduction you send through WIPO; if your international registration is in colour, the China protection follows that colour. If you want colour flexibility, the international reproduction should be black and white.

The same choice interacts with your **Chinese-language version** of the mark: file the Latin and Chinese marks, both in black and white, then add colour versions only where needed. This is a document-preparation decision, not a fee decision — the official fee is **CNY 270 per class either way**, so the cost of getting it wrong is a second filing plus 6–9 months, not a bigger cheque today.

**19. What documents does a foreign company or individual need to file a Chinese trademark — and does the business license need notarization or an apostille?**

A foreign applicant does not need a Chinese subsidiary to *own* the mark, but the file must be complete before the recorded Chinese agent submits it. The core set:

- **Identity document.** Company: a clear scan of the business registration certificate / certificate of incorporation / company-register extract. Individual: passport copy (or national ID).
- **Name and address in both languages.** The applicant's full legal name and address in the original language plus one fixed, standard Chinese translation; the Chinese form must be identical, character for character, on the application, the POA and every attachment.
- **Power of Attorney (POA / 商标代理委托书)** to the CNIPA-recorded Chinese agent, stating the applicant's **nationality** and the scope of authorization (filing, office-action / refusal review, opposition, renewal, etc.), signed by the individual or sealed/signed by an authorized officer of the entity. A POA limited to "filing" may not cover a later refusal review or opposition.
- **Mark specimen and class list.** High-resolution specimen; decide black-and-white vs colour (FAQ 18); list the classes with **CNIPA-standard Chinese goods/services items** (the first 10 items are included in the official fee).
- **Authentication of the foreign certificate — situation-dependent.** Whether the registration extract must be authenticated depends on the applicant's country and current reciprocity practice: (a) **notarization + consular legalization** through the Chinese embassy/consulate; (b) an **apostille** for countries party to the Hague Apostille Convention, which replaces consular legalization; or (c) in some situations a clean copy plus certified translation is accepted without notarization. Hong Kong, Macao and Taiwan documents follow local notarization plus the designated mainland transmission channel.
- **Certified Chinese translation**, with the translator's seal where expected; goods/services must be translated into CNIPA standard items, not literal free translation.
- **Priority document** only if claiming Paris Convention priority (FAQ 17): the certified copy of the home filing, due within 3 months of the China filing.

Even where notarization is waived, a sealed Chinese translation and name/address consistency are still required. Authentication routes and reciprocity arrangements can change, so the agent confirms the exact route against the applicant's country before documents are collected. Full checklists: [required-documents checklist](templates/required-documents-checklist.md) and [POA / notarization notes](templates/power-of-attorney-and-notarization-notes.md).

**20. I bought back (or want to sell) a Chinese trademark — how does the assignment work, and does a license have to be recorded?**

This covers buying back a squatted mark (see FAQ 7) and selling or transferring an existing registration.

- **Assignment by agreement.** Assignor and assignee sign a written assignment agreement and file the assignment **jointly** with CNIPA — both are applicants. The assignee must guarantee the quality of the goods or services under the mark. Basis: **Trademark Law Art. 42** (2019 Law; **Art. 46** in the revised Law effective 1 Jan 2027) and **Regulations for the Implementation Art. 31**.
- **All identical/similar marks move together.** The assignor must transfer, in the same assignment, every identical or similar mark registered on the same or similar goods/services in its name. This rule also reaches: (a) **Madrid designations** extending to China that are identical or similar; (b) pending applications that have already reached a substantive conclusion (preliminary approval, refusal review or opposition proceedings), transferred by analogy; and (c) live pending applications, which may be bundled. If the same/similar marks are **not** bundled, CNIPA orders rectification within a set period; failure to rectify means the assignment application is **deemed abandoned**. A one-mark-multi-class registration transfers **all classes together** — you cannot sell one class and keep another on the same registration.
- **Other transfer routes (移转, transmission).** Inheritance, merger, restructuring, or a court judgment transfers the right through a transmission application supported by the relevant certificate or legal document; the right does not pass by contract alone.
- **When the right passes.** After CNIPA approves the assignment it publishes the assignment; the assignee owns the exclusive right **from the publication date**. Recordal matters: an unrecorded assignment **cannot be asserted against a bona fide third party**, so do not rely on the signed contract alone.
- **Official fee.** Assignment recordal: **CNY 450 online / CNY 500 paper per class**, charged per class.
- **Foreign assignee.** A non-mainland assignee does not need a Chinese address to own the mark, but the application must designate a **mainland document recipient** for later CNIPA correspondence.
- **Licensing instead of selling.** The licensor files the license contract for recordal with CNIPA within the contract term; the recordal must identify the licensor, licensee, term, license type (exclusive / sole / non-exclusive) and licensed goods/services. Fee: **CNY 135 online / CNY 150 paper per class**. One filing corresponds to **one licensee** — a new licensee, or a renewed contract, needs a fresh filing and fee. Recordal perfects the license against third parties; the licensee must indicate its own name and origin on the goods, and sub-licensing needs the licensor's consent. Recordal does **not** change ownership; assignment does.
- **Due diligence before buying back a mark.** Confirm the registration is valid and not under an opposition, invalidation, non-use cancellation, pledge or existing license; check that the same/similar marks can be bundled; agree the assignment agreement and transfer schedule before any payment.

Worked through step by step: [assignment & license recordal checker](https://huaqingip.com/china-ip-tools/trademark-assignment-checker.html) and [licence recordal checker](https://huaqingip.com/china-ip-tools/trademark-license-recordal-checker.html).

**21. CNIPA sent me a 补正 (correction) notice — what is the deadline, and what happens if I miss it?**

A **补正 notice** is not a refusal. It means the application was received and a filing date is on record, but something in the papers or the goods/services list does not meet the formal requirements, and CNIPA wants it fixed before examination continues. Treat it as a hard deadline, not a comment.

- **Thirty days from receipt — no extension.** **Art. 18 of the Regulations for the Implementation of the Trademark Law** (the 2014 regulations remain in force until the new implementing rules issue) requires the applicant to correct "according to the specified content" and return it to the Trademark Office **within 30 days from the date of receipt of the notice**. There is no statutory extension and no second round.
- **Correcting in time keeps your filing date.** The same article is explicit: correct and return within the period and **the filing date is retained**. That filing date is what beats a later squatter and what your Paris priority and opposition position hang off — losing it costs more than the whole correction.
- **Missing it kills the application, not just the correction.** If the period expires without correction, **or the correction does not follow the specified content**, CNIPA **does not accept the application (不予受理)** and says so in writing. The file is over: you must file again with a **new filing date**. Priority can only be re-claimed if you are still inside the 6-month Paris window (FAQ 17); the China date itself is gone.
- **"Receipt" means the date on the notice, not the day you read the email.** With electronic service through the online filing system, count from the date the document is served into the system. Foreign applicants routinely lose a week because the PDF sits in a mailbox or is forwarded late by a foreign associate — the Chinese agent's copy is the operative one.
- **No separate official fee.** CNIPA's published fee schedule contains no correction fee; the cost of a 补正 is time, translation and agent work.
- **Legally it does not extend the examination clock** — Art. 11 of the Regulations excludes the correction period from the examination time limits, so a corrected case is not "late" in law. In practice it still adds weeks to the 6–9 month planning range.
- **What usually triggers one.** Non-standard or vague goods/services wording (FAQ 16); a specimen that is blurry, cropped, or inconsistent with the stated mark type (FAQ 18); applicant name/address that does not match the identity document character for character, or a missing fixed Chinese translation; a POA that omits nationality, scope or a valid signature/seal (FAQ 19); a priority claim whose details cannot be matched or whose certified copy is missing (FAQ 17); internal inconsistencies in a multi-class filing.
- **What to do, in order.** (1) Read the notice — it lists each item and the exact wording CNIPA will accept. (2) Have the Chinese agent draft the correction **strictly to that wording**; an improved rewrite of your own is treated as non-compliance. (3) Return it through the online system before the deadline and keep the submission receipt. (4) Do **not** "re-file to be safe": a fresh application forfeits the retained filing date and starts the clock again.
- **Don't confuse it with 驳回.** A refusal is a substantive decision and gives you **15 days** to request review (FAQ 9). A 补正 is procedural: there is no review route, only compliance or loss.
- **Madrid designations are a different channel.** Irregularities in an international registration reach you as a **WIPO irregularity notice (不规范通知)**, not a national 补正 — CNIPA opened an online reply function for these on **16 December 2025**. Same mindset: the reply window is short, and it must be in the form the International Bureau/CNIPA specifies, in Chinese, through the recorded agent.

See **[Guide 03 →](guides/03-responding-to-refusal-office-action-opposition.md)** for how a 补正 sits alongside refusal, opposition and cancellation deadlines.

## 🤝 Need hands-on help from a CNIPA-recorded Chinese agency?

This toolkit is maintained by **Huaqing Innovation (Huaqing IP / 华青创新)**, a trademark agency recorded with CNIPA. We help foreign applicants and overseas law firms with China national filings, Madrid China-phase responses, refusal review, opposition/invalidation, renewal, Chinese-name strategy, and platform IP enforcement (Tmall / Douyin / Pinduoduo / 1688).

- 🌐 Website / rate card: **[Huaqing IP](https://huaqingip.com)**
- ✉️ Email: **ip@huaqingip.com**
- 📅 Book a free 30-min consultation: **[calendly.com/huaqingip/30min](https://calendly.com/huaqingip/30min)**
- 💬 Submit an inquiry: **[GitHub Issues](https://github.com/fangwenhe/china-trademark-toolkit/issues/new)**
- For overseas IP firms: ask for our **foreign-associate (correspondent) wholesale rate schedule**.

## 🔗 Official references

- CNIPA official site — 国家知识产权局: https://www.cnipa.gov.cn
- China Trademark Network (trademark query / TMDB) — 中国商标网: https://sbj.cnipa.gov.cn
- WIPO Madrid System (designate China): https://www.wipo.int/madrid/en
- Nice Classification (WIPO, international baseline): https://www.wipo.int/classifications/nice/en

## ⚠️ Disclaimer

This repository is **general information for convenience only and is not legal advice**. Chinese trademark law, fees, examination practice and forms change — always confirm against official CNIPA publications and obtain advice tailored to your case. We are Chinese trademark agents; we do not opine on foreign law.

## 📄 License & citation

- Code / tools: **MIT License**.
- Guides, datasets and written content: **CC BY 4.0** — you may reuse them with attribution and a link back to this repository (attribution required and appreciated).

## 🧾 Changelog

See **[CHANGELOG.md](CHANGELOG.md)** for dated updates (official fee/timeline changes, new guides and FAQ entries). The repository is actively maintained.

## 🏷️ Topics

`trademark` `china` `cnipa` `intellectual-property` `brand-protection` `trademark-registration` `first-to-file` `madrid-protocol` `nice-classification` `amazon-seller` `cross-border-ecommerce` `legaltech` `open-data` `ip-lawyer` `trademark-search` `china-business` `compliance` `foreign-associate`
