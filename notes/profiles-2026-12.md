# Profile check — 2026-12 (run 2026-12-01)

Second monthly profile check, following `notes/profiles-2026-11.md`. All 40 files now have `profile.last_verified: "2026-12-01"`, and every new source URL below was added to that file's `profile.sources`. All files parse and `python3 web/build.py` ran cleanly. No events, companies, spinouts or lab entries were added or removed.

## Summary

| Folder | Files checked | Files with changes |
|---|---|---|
| data/pharma | 15 | 7 (gilead, gsk, lilly, merck, pfizer, roche, takeda) |
| data/builders | 5 | 1 (flagship) |
| data/investors | 8 | 1 (gv) |
| data/labs | 12 | 7 (berkeley, broad, caltech, dana-farber, oxford, penn, stanford) |
| **Total** | **40** | **16** |

"Changes" excludes `last_verified` and sources added only to confirm a value. harvard.json gained a source URL but no value change. No pharma company announced a CEO change in 2026 beyond those already stored (GSK Miels from 1 Jan, Sanofi Garijo from 1 May, Takeda Kim from 24 Jun).

## Currency conversions

New non-USD values use approximate current rates (XE, 1 Dec 2026):
- **JPY:** 159.9 JPY/USD.
- **CHF:** 1.1826 USD/CHF.

Takeda's Entyvio and Takhzyro keep last month's ~153.7 JPY/USD conversion, and so does its `revenue_usd`, so the Takeda product list now mixes two rates. The order isn't affected, but re-convert the whole list on one rate when FY2026 results arrive.

## Changes

### Pharma
- **takeda.json** `employees` / `employees_year`: 49095 / "2023" → 47029 / "2026" (FTE permanent staff, 31 Mar 2026). Source: https://assets-dam.takeda.com/image/upload/Global/Investor/ASR/E_FY25_ASR.pdf
- **takeda.json** `top_products`, re-ranked by FY2025 (year to 31 Mar 2026) revenue. Same source.
  - New entries: Immunoglobulin portfolio 4,944M (¥790.6B), Vyvanse/Elvanse 1,271M (¥203.2B), Gattex/Revestive 911M (¥145.7B), Takecab/Vocinti 899M (¥143.7B).
  - Kept: Entyvio 6,230M and Takhzyro 1,460M.
  - Removed: Velcade (not broken out), Ninlaro (¥82.1B), Iclusig (¥75.0B), Eohilia (¥8.8B).
  - Just below the cut: Albumin ¥140.3B, Adcetris ¥140.2B.
  - This closes last month's open item.
- **takeda.json** `venture_arm.founded`: "" → "2001". Source: https://www.takeda.com/what-we-do/research-and-development/takeda-ventures/
- **gsk.json** `employees` / `employees_year`: 65000 / "2026" → 66800 / "2025" (at 31 Dec 2025). Source: https://www.gsk.com/en-gb/investors/why-invest-in-gsk/
- **roche.json** `employees` / `employees_year`: 103249 / "2024" → 112774 / "2025". Source: https://xtalks.com/top-30-biggest-pharma-companies-in-2026-by-employee-number-4705/ (trade press only; see "Weaker sourcing").
- **roche.json** `venture_arm.fund_size_usd`: null → 887000000 (CHF 750M evergreen fund at 1.1826). Source: https://www.roche.com/venturefund
- **lilly.json** `top_products`, FY2025 values filled from the 10-K revenue-by-product table. Source: https://www.sec.gov/Archives/edgar/data/59478/000005947826000013/R48.htm
  - Trulicity: null → 4,276M.
  - Taltz: null → 3,563M.
  - Jardiance: null → 3,432M. The table total says 3,432; its US + ex-US parts add to 3,431.
  - This closes last month's open item.
- **gilead.json** `revenue_usd`: 29440000000 → 29443000000 (exact FY2025 figure; closes last month's open item). Source: https://www.gilead.com/news/news-details/2026/gilead-sciences-announces-fourth-quarter-and-full-year-2025-financial-results
- **merck.json**: rounded values replaced with Merck's exact FY2025 figures (precision fixes, not real changes). Source: https://www.merck.com/news/merck-highlights-progress-advancing-broad-diverse-pipeline/
  - `revenue_usd`: 65000000000 → 65011000000.
  - Keytruda: 31.7B → 31,680M.
  - Gardasil: 5.2B → 5,233M.
  - Januvia/Janumet: 2.5B → 2,544M.
  - Bridion: 1.8B → 1,841M.
- **pfizer.json**: rounded values replaced with Pfizer's exact FY2025 figures (precision fixes, not real changes). Source: https://annualreview.pfizer.com/
  - `revenue_usd`: 62580000000 → 62579000000.
  - Eliquis: 7.9B → 7,961M.
  - Prevnar family: 6.5B → 6,494M.
  - Vyndaqel family: 6.4B → 6,380M.
  - Comirnaty: 4.4B → 4,367M.
  - Ibrance: 4.1B → 4,122M.
  - Paxlovid: 2.4B → 2,362M.

### Builders
- **flagship.json** `leadership`: added "Paul Biondi — Managing Partner" (closes last month's open item). Sources:
  - https://biocentury.com/article/655017/biondi-becomes-managing-partner-at-flagship (BioCentury, Feb 2025, fetched).
  - https://www.flagshippioneering.com/people/paul-biondi (403; seen as a search snippet only).

### Investors
- **gv.json** `aum_usd`: null → 13000000000 ("over $13 billion"). Sources: https://gv.com/about, https://gv.com/press

### Labs
- **berkeley.json** `programs[4]`: "IGI-Bakar Labs building (planned, 2028-29)" → "IGI-Bakar Labs building (under construction since spring 2026, completion spring 2029)". Sources:
  - https://capitalstrategies.berkeley.edu/node/920
  - https://www.turnerconstruction.com/insights/turner-celebrates-groundbreaking-of-the-innovative-genomics-institute-bakar-labs-building
- **broad.json** `programs[0]`: "Merkin Institute of Transformative Technologies in Healthcare" → "Merkin Institute for Transformative Technologies in Healthcare". This is a correction to match the Broad's own heading; no source says the name changed. Source: https://www.broadinstitute.org/merkin-institute-transformative-technologies-healthcare
- **caltech.json** `programs[0]`: "Caltech Seed fund (with Wilson Hill Ventures)" → "…; renamed The Gates Investment Fund". The entry now overlaps with `programs[3]`. Source: https://innovation.caltech.edu/new-ventures/the-fund-at-caltech
- **caltech.json** Raymond J. Deshaies `lab`: "Biology (Deshaies Lab)" → "…; left for Amgen in 2017, emeritus since 2025". `known_for` gets "; emeritus since 2025".
  - Source for the emeritus status: https://directory.caltech.edu/personnel/deshaies
  - The 2017 Amgen date comes from a snippet of https://www.businesswire.com/news/home/20250731140486/en/Xencor-Appoints-Raymond-Deshaies-Ph.D.-to-Board-of-Directors (403).
- **dana-farber.json** `programs[2]`: "DFCI LAUNCHPAD Center for Antibody Discovery" → "DFCI LAUNCHPAD (Lab for Antibody & Nanobody Phage Display & Discovery)". Source: https://www.dana-farber.org/research/departments-centers/antibody-based-immunotherapies-discovery-to-translation/launchpad
- **oxford.json** Luke Alphey `lab`: "Oxford Insect Technologies founder" → "…; now Professor (Chair in Genetics), Department of Biology, University of York". `known_for` gets "; now at University of York". Source: https://www.york.ac.uk/biology/our-staff/luke-alphey/
- **oxford.json** Hagan Bayley `lab`: "Department of Chemistry" → "…; also Executive Director of EIT Oxford's Materials & Devices for Life Sciences institute (announced Oct 2025)". This is an extra role, not a move. Sources:
  - https://eit.org/people/professor-hagan-bayley
  - https://eit.org/news/professor-hagan-bayley-to-lead-bold-new-institute-at-eit-oxford-materials-and-devices-for-life-sciences
- **oxford.json** Bent Jakobsen `lab`: "… (Avidex origin)" → "…; now CEO of Accession Therapeutics". Source: https://www.accessiontherapeutics.com/
- **penn.json** James M. Wilson `lab`: "Penn Gene Therapy Program (former director)" → "…; left Penn in 2024 to become CEO of GEMMA Biotherapeutics". `known_for` gets "; left Penn in 2024 (GEMMA Biotherapeutics)". Sources:
  - https://pci.upenn.edu/?p=19810
  - https://www.biopharmadive.com/news/jim-wilson-upenn-depart-gemma-bio-franklin-biolabs-gene-therapy/723110/
- **stanford.json** Stephen Quake `lab`: "…; on leave Oct 2026–Jun 2027" → "…; appointed Full Professor at ETH Zurich (D-BSSE / BRCCH Basel) from Aug 2026". `known_for` gets "; joining ETH Zurich in 2026". Sources:
  - https://www.admin.ch/en/newnsb/zjyowJECuGkblhupmGZs5 (ETH Board, 22 May 2026)
  - https://brc.ch/stephen-quake-appointed-as-brcch-professor-of-biophysics-and-biomedical-engineering/

## Weaker sourcing (applied, but worth a second look)

- **roche.json `employees` (112,774):** from Xtalks plus two aggregators that cite the 2025 annual report (both 403). Roche's own page says only "more than 100,000", which is consistent. Revert if only a primary source will do.
- **takeda.json `employees`:** the annual securities report (47,029) and 20-F (~47,000) agree. A June 2026 factsheet says "approx. 50,000", a rounded figure. The 49,095 that was stored is the report's own 2023 count, so the filing figure was applied.
- **Merck, Pfizer and Gilead precision fixes:** these replace rounded numbers with exact company figures. No value actually changed.

## Disagreements between sources (current value kept)

- **thrive.json `aum_usd` (kept null):** Bloomberg (Feb 2026) says ~$50B. A Form ADV summary (https://www.formds.com/investment-advisers/thrive-capital, filed 6 Jul 2026) gives $50.49B regulatory AUM. Others say $60B or $25B. Applying 50490000000 is a reasonable call if the ADV summary is acceptable.
- **gv.json:** older press says ~$10B AUM; GV's own pages say $13B+, and that was applied.
- **gv.json, Krishna Yeshwant (kept as Managing Partner):** GeneOnline (Sep 2026, https://www.geneonline.com/takeda-rd-president-andy-plump-and-gv-managing-partner-krishna-yeshwant-announce-retirements/) says he is preparing to step down, with no date. GV's team page still lists him. **Re-check next month.**
- **atlas.json `aum_usd`:** third parties give $2.2B–$3B. Kept $2.7B.
- **foresite.json `aum_usd`:** "more than $3.5B" in most sources, "more than $3B" in one 2026 release. Kept $3.5B.
- **thirdrock.json:** F4 Fund, Crunchbase and TheOrg still call Levin and Starr partners; the firm says retired. Kept the firm's version.
- **flagship.json:** a ZoomInfo page names a different CEO; every other source says Afeyan. Kept.
- **pfizer.json venture arm:** a $900M summary vs the 2018 release ("over $1B"). Kept $1.0B.
- **jnj.json `employees`:** the 10-K gives 140,800 headcount and 138,200 FTE. Stored 138,200 (FTE) kept.
- **merck.json GHI Fund:** founded 2010 or 2011; size $125M (2011), $500M (2019) or $600M (aggregator). Left blank/null.
- **merck.json `therapeutic_areas`:** Merck's fact sheet lists oncology, vaccines, infectious diseases, cardiometabolic & respiratory, immunology, neuroscience and ophthalmology. The stored list has "Diabetes", "Cardiovascular & pulmonary" and "Animal health" (a business segment), and lacks neuroscience and ophthalmology. Not changed; needs an editorial decision.
- **pfizer.json `therapeutic_areas`:** Pfizer names four priority areas (Oncology, Vaccines, Internal Medicine, Inflammation & Immunology). The stored list also has Anti-infectives and Hematology/rare disease. Not changed; needs an editorial decision.
- **novartis.json venture fund size:** $750M, $200M or CHF 300M across third parties. Kept $750M.
- **roche.json venture fund:** Crunchbase and Shizune say CHF 500M; Roche says CHF 750M. Applied Roche's figure.
- **uw-ipd.json, Lance Stewart:** his IPD page still says "Interim Executive Director". The faculty list shows no Executive Director (Baker Director, King Deputy). Rosetta Commons says he is retiring. Kept the current annotation.
- **stanford.json, Quake:** BRCCH gives an Aug 2026 start; Stanford shows leave Oct 2026–Jun 2027. No resignation found, so the text says "appointed", not "moved".
- **oxford.json:**
  - "OUI Incubator" vs "Startup Incubator": OUI uses both names. Kept.
  - Accession founding year: 2020 or 2021. Left out of the text.
  - Bayley: a part-time Chemistry post is unverified. Left out.
- **cambridge.json:** a June 2024 Cambridge Enterprise post says Cambridge Enterprise Ventures is the new name of the University Venture Fund. The funds page still lists the old name. Both entries kept, though they may be the same fund.
- **berkeley.json IGI–Bakar completion:** one summary says end-2028; Berkeley says spring 2029. Used Berkeley's date.

## Couldn't check / left open

**Pharma**
- **Venture arms:** no current fund size published for AbbVie (abbvie.com 403), Amgen (aggregator says $300M after 2018, unconfirmed), Lilly Ventures (2001 founding seen only in aggregators), JJDC, BMS, Gilead (no branded fund), Merck GHI, AstraZeneca (MedImmune Ventures' status unknown), Novartis, Novo Holdings or Takeda.
- **SR One Fund III:** not closed; a Jun 2026 Form D shows a $600M target. The stored $500M is Fund I.
- **AstraZeneca:** no CEO succession announcement found; absence isn't proof.
- **Revenue, HQ, ticker for non-US pharma:** re-checked only for Takeda (¥4,505.7B, unchanged). The rest stay at last month's verified values.
- **novo.json:** NovoRapid, Tresiba and NovoSeven are still not broken out; only the insulin and rare blood disorder totals are. Novo's therapeutic areas weren't re-checked in detail.
- **sanofi.json `therapeutic_areas`:** the site lists five R&D areas; the stored seven weren't contradicted and were kept.
- **gsk.json GBP rate:** the reconciliation is still open, since no GSK money values changed.
- **jnj.json:** the DePuy Synthes separation is still pending (expected around Apr–Oct 2027). "Orthopaedics" stays.
- **pfizer.json `employees` (~75K):** now backed by Pfizer's investor page; the 10-K section couldn't be read.
- **Blocked sites:** investor.lilly.com (403); the SEC 10-K XBRL was used instead.
- **2026 year-to-date shifts** from last month's notes still apply. Re-rank all `top_products` after FY2026 results in early 2027.

**Builders and investors**
- **flagshippioneering.com:** still 403. Paul Parker, Doug Cole, Stephen Berenson, Yvonne Hao and Adrian Rawcliffe were not added (no fetched confirmation).
- **archventure.com/team:** 403 this month. Leadership was confirmed from the ARCH Fund XIV Form D, which doesn't show McDonnell's CFO/CAO titles.
- **Funds still not closed:**
  - ARCH Fund XIV: $3B target, $0 sold.
  - Third Rock VII: $750M, $0 sold.
  - General Catalyst XIII: ~$10B talks.
  - NEA 19: Form D filed Dec 2025, JIC committed $100M; no close announced.
  - Khosla's $5.5B raise: "in talks".
  - SR One III (see Pharma).
- **khosla.json:**
  - Bermingham is still off the team page; no departure announcement found. Kept.
  - The ~$4B 2025 fund set comes from Bloomberg via secondary outlets, unconfirmed; `latest_fund` stays VIII.
  - An aggregator shows a Khosla Ventures IX Form D (~$1.95B offering); the EDGAR filing wasn't fetched.
- **AUM still null, no firm figure:** ARCH (aggregators $9–12B), Third Rock, Khosla ($15–16B aggregators) and NEA ($25–35.6B aggregators).
- **General Catalyst `aum_usd` (700000000):** still the life-sciences deployment figure, not AUM (firm-wide AUM is >$43B per TechCrunch, Feb 2026). Field meaning needs a decision.
- **a16z-bio.json:** `hq` stays blank (the firm says it has no HQ; Menlo Park is listed first). The Bio + Health team page shows no members.
- **thrive.json:** Ayogu's "leads healthcare" and "joined 2024" are unconfirmed.
- **thirdrock.json:** Levin and Starr retirement dates not found.

**Labs**
- **mit.json:** Tom Knight's status rests on Wikipedia only. synbio.mit.edu doesn't resolve.
- **oxford.json:** Alphey's York start date not found. Sarah Gilbert's Jenner page is 403; the Royal Society shows her still at Oxford.
- **penn.json:** "Penn Medicine Co-Investment Program" isn't on PCI's pages (the closest is the Dean's Innovation Fund). Left.
- **ucsf.json:**
  - Boyer's emeritus status rests on third-party biographies only.
  - Kriegstein's Broad Center title is inconsistent across UCSF pages.
  - The XiR program isn't on the Innovation Ventures home page.
- **stanford.json:** K. Christopher Garcia's profile URL is 404; no current profile found.
- **caltech.json:** Quake's ETH start isn't confirmed (Caltech entry covers 1996–2005 only, so left). The Caltech Innovation Center wasn't checked.
- **dana-farber.json:** Eric Fischer's director vs co-director title is unresolved; cpd.dana-farber.org doesn't resolve.
- **berkeley.json:** Tjian and Rape are listed only on undated pages.
- **cambridge.json:** Knowles's Cavendish affiliation appears only on an undated NanoDTC profile.
- **broad.json:** whether the Deerfield partnership is still active wasn't confirmed.

**Settled this month with no change needed:**
- Berkeley: Schaffer still directs Bakar Labs; SkyDeck and BEVC are active.
- Broad: DepMap entered Phase 3 (Apr 2026); the Stanley Center still exists.
- Cambridge: Cambridge Enterprise Ventures and the Technology Investment Fund exist; Kouzarides is still at the Gurdon and Milner; Cambridge Innovation Capital is still active.
- Harvard: Sinclair confirmed by a Harvard page.
- Foresite: the leadership changes still hold.
- All 12 tech-transfer URLs resolve to the right office.

**Note:** one search result page (Dealroom) carried embedded text addressed to AI tools. It was ignored and not used as a source.
