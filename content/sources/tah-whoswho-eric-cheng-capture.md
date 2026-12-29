---
title: "TAH Who's Who profile capture — 272. Eric Cheng 鄭晧"
type: source
tags:
  - source
  - tah-foundation
  - tah-whos-who
verification_status: pending
last_reviewed: 2026-11-12
---
# TAH Who's Who profile capture — 272. Eric Cheng 鄭晧

## Archive Statistics

Counts from this file, not a collection census.

- body tokens (whitespace): 1102
- wikilinks: 10


Primary capture of the subject's own self-reported TAH Foundation Who's Who record,
archived on this box as two distinct artifacts. Preserved in full because the
biographical fields are self-reported and the live site is editable.

## Subject
- [[people/eric-cheng|Eric Cheng 鄭晧]] — TAH Who's Who record #272

## Capture 1 — crawled profile page
- **File:** `knowledge/web-archives/taiwaneseamericanhistory-org/person/eric-cheng.json`
- **Original:** [https://taiwaneseamericanhistory.org/person/eric-cheng/](https://taiwaneseamericanhistory.org/person/eric-cheng/)
- **Record id:** 72844 · **type:** `tah_person` · **profession taxonomy (7 tokens):** `artist`,
  `cellist`, `engineer`, `musician`, `photographer`, `publisher`, `software engineer`
  (`person_profession-*` in `class_list`; numeric `person_profession: [2226, 2274, 2227, 2250, 1044, 2078, 283]`)
- **`modified` on source:** 2026-06-19T16:29:59 (`page_bytes`: 55,233 raw HTML; `page_text` is the
  trafilatura-extracted text)
- **Site-rendered header:** `Who's Who Taiwanese American Profile · Last updated: June 19, 2026`
- **Verbatim fields (self-reported):** Name `Eric Cheng` / `鄭晧` · Birth Year `1975` ·
  Birth Place `San Diego, CA` · Address `San Francisco, CA` · `First year, first city and state
  in the U.S.` field present and **empty**
- **Family:** `1. Wife: Pam` · `2. Daughter:` (empty) · `3. Son:` (empty) ·
  `4. Father: 鄭德昌 Edward` · `5. Mother: 賴淑卿 Shu` — structured `family` carries the three
  filled rows, `family_filled: true`
- **Education:** 1. Stanford Univ. — B.S., Computer Science (year empty) ·
  2. Stanford Univ. — 1998 — M.S., Computer Science
- **Employment:** 1. Embarcadero Road — 1998 — Software Engineer · 2. Publisher — 2001 ·
  3. Photographer — 2001 · 4. Software contractor — 2001
- **Accomplishment:** empty · **Publication (non-professional):** empty · **Hobby:**
  `1. Playing the cello` · `2. traveling`
- **Website or Blog:** `http://echeng.com/` · `http://wetpixel.com/` — the only outward-facing
  claims on the record beyond the resume fields
- **Site-rendered second block (below the form fields):** `Eric Cheng` · `Hanzi Name 鄭晧` ·
  `Birth Year 1975` · `Birthplace San Diego, CA` · `Residence San Francisco, CA` · then the same
  degrees and positions rendered as `Education / Stanford University / B.S., Computer Science`,
  `Stanford University / M.S., Computer Science (1998)` and `Position / Embarcadero Road /
  Software Engineer (1998-)`, `Publisher (2001-)`, `Photographer (2001-)`,
  `Software Contractor (2001-)`
- **Closing line rendered on the profile:** `Travel the roads paved by those who came before us.`
  — sits in the site chrome directly above the TAH Foundation mission paragraph; see *What this
  capture does NOT establish*.

## Capture 2 — encyclopedia entry dump
- **File:** `knowledge/web-archives/taiwaneseamericanhistory-org/posts/272-eric-cheng-%e9%84%ad%e6%99%a7201502.md`
- **Original:** [https://taiwaneseamericanhistory.org/272-eric-cheng-%e9%84%ad%e6%99%a7201502/](https://taiwaneseamericanhistory.org/272-eric-cheng-%e9%84%ad%e6%99%a7201502/)
- **Title:** `272. Eric Cheng 鄭晧/2015/02` · the vault works record and the posts index
  (`knowledge/web-archives/taiwaneseamericanhistory-org/posts/index.jsonl`, post id 10456) both
  date it 2015-02-06
- Field set identical to Capture 1: name pair, birth year `1975`, `San Diego, CA` birthplace,
  `San Francisco, CA` address, the Family block (Wife Pam, empty Daughter/Son rows, both parents),
  both Stanford degrees, the four employment rows, the Hobby pair, and the two Website-or-Blog
  URLs. `Accomplishment` and `Publication(Non-professional ones)` are empty headings.

## Sidecar
`knowledge/web-archives/taiwaneseamericanhistory-org/person/eric-cheng.json` carries a structured
`sidecar`: `hanzi: 鄭晧` · `birth_year: "1975"` · `birthplace: "San Diego, CA"` ·
`roles: ["engineer", "artist"]`. The sidecar carries two roles where the `class_list` taxonomy
above carries seven — it drops `cellist`, `musician`, `photographer`, `publisher`, and
`software engineer`. The `cellist` token is corroborated inside the same self-report by the
`Hobby: Playing the cello` field; the sidecar's role set under-reports the record and must not be
used as the profile's role list.

## Twin check (2026-11-12)
The two artifacts are **distinct records, not archive twins**: whitespace-stripped,
frontmatter-excluded body md5 `432372c41396` (972-byte file — the encyclopedia-entry dump) vs
`7ce687a9e2b5` (1,346-byte file — the vault works record); Capture 1's `page_text` is a third,
larger text (55,233 raw HTML bytes on source). The education/employment/hobby field set therefore
occurs twice within Capture 1 (form fields + site-rendered block) and once in Capture 2.
Repetition of one field set within the same self-report is **not** independent corroboration.

## What this capture does NOT establish
- No U.S. arrival year or first city (`First year, first city and state in the U.S.` empty), no
  graduation year for the B.S., and no end years for any employment row (`1998` / `2001` are start
  years only).
- `Embarcadero Road` (1998, Software Engineer) is recorded exactly as self-reported. No press item,
  company record, or community article naming 鄭晧 / Eric Cheng with that employer exists on this
  box, so what company or product this line refers to is unresolved.
- The two Website-or-Blog URLs (`echeng.com`, `wetpixel.com`) are self-reported links only. Nothing
  on this box attributes either site to this subject independently, and neither was fetched —
  whether they are his is `unknown`, not `sourced`.
- `Wife: Pam` carries no surname; the empty `Daughter:` / `Son:` rows are present-but-blank — an
  absence of record, not evidence of an absence of children.
- The `Travel the roads paved by those who came before us.` line cannot be attributed to the
  subject as his own words and is not quoted as one — it is site chrome shared by these profiles.
- Corpus corroboration grep (2026-11-12): `grep -rlF '鄭晧' content knowledge` returns 23 files and
  `grep -rlF 'Eric Cheng'` returns 20, but every non-machine hit is this subject's own person page,
  the works/index/source-hub listings, or **kin records naming him as a relation** — the parents'
  profiles (`whos-who-347-edward-cheng.md`, `whos-who-882-shu-ching-cheng.md`: `3. Son: Eric(鄭晧)`)
  and the sister's profile (`whos-wendy-cheng.md` / `wendy-cheng.json`: `Brother: Eric Cheng`).
  No memoir, letter, community record, or press item about him exists on this box.
- Machine indexes (`units.jsonl`, `posts/index.jsonl`, `ee-vault-index.v*`,
  `taiwaneseamericanhistory-org-family.json`, `tdm-page-title-index.json`,
  `taiwanjustice-net-priority-lexicon.json`) are harvest roll-ups, not sources.
- The one same-name cluster outside TAH: two 2013–2014 TAP-LA event notices
  (`knowledge/web-archives/taiwaneseamerican-org/social-mixer-with-tap-in-la.md`,
  `dinner-series-with-tap-in-la-3.md`) name `eric.cheng@tap-la.org` as the Los Angeles contact —
  **name-identity HOLD, not this subject** (see the Gaps block on the person page).
- The works page [[works/taiwaneseamericanhistory-org/272-eric-cheng-e9-84-ad-e6-99-a7201502|TAH #272]]
  is a bibliographic-only record (`value_band: B`, "Bibliographic record only. Full text stays in
  the vault") and carries none of the biographical fields above.
- zh.wikipedia / Wikidata: not probed on this card (WEB-PASS lane owns that lookup). **OPEN
  QUESTION for the board:** the cello/musician and publisher/photographer claims are load-bearing
  identity lines and are all single-source self-report; the wetpixel/echeng URLs are the cheapest
  cross-check and neither has been fetched — that is the next lane's work.

## Related
- [[people/eric-cheng|Eric Cheng 鄭晧]] — the subject
- [[works/taiwaneseamericanhistory-org/272-eric-cheng-e9-84-ad-e6-99-a7201502|272. Eric Cheng 鄭晧 / 2015/02]] — the
  vault's bibliographic record for the same entry
- [[works/taiwaneseamericanhistory-org/whos-who-347-edward-cheng|347. Dr. Edward Cheng 鄭德昌博士]] — the
  father's record, which names him as son
- [[works/taiwaneseamericanhistory-org/whos-who-882-shu-ching-cheng|882. Shu-Ching Cheng 賴淑卿]] — the
  mother's record, which names him as son
- Dr. Edward Cheng 鄭德昌 · Shu-Ching Cheng 賴淑卿 —
  the parents' person pages
- [[organizations/taiwaneseamericanhistory-org|taiwaneseamericanhistory.org]] — the publishing body
- [[sources/taiwaneseamericanhistory-org|taiwaneseamericanhistory.org source hub]]

## Related Pages

- [[people/eric-cheng]]
- [[works/taiwaneseamericanhistory-org/272-eric-cheng-e9-84-ad-e6-99-a7201502]]
- [[works/taiwaneseamericanhistory-org/whos-who-347-edward-cheng]]
- [[works/taiwaneseamericanhistory-org/whos-who-882-shu-ching-cheng]]
- people/dr-edward-cheng
- people/shu-ching-cheng
- [[organizations/taiwaneseamericanhistory-org]]
- [[sources/taiwaneseamericanhistory-org]]
