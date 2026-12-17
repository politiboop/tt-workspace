# Hostile fact-check: who-runs-public-health (HHS report card)

Checked on November 25, 2026, against `src/data/who-runs-public-health.json` (updated 2026-11-23), `src/pages/who-runs-public-health.astro`, the saved reference texts, the seed tracker entries and live sources. Findings run from most to least severe.

---

## 1. STALE: Overton's nomination was withdrawn on November 17
- **Where:** `meta.statusText`; `ledger[fda].now[2]` (Heidi Overton, role "Nominee", gap "We found no Senate confirmation vote through November 20, 2026"); `watch[1]` ("A vote on Heidi Overton").
- **As written:** "Trump named Heidi Overton in August, and we found no confirmation vote through November 20."
- **What the source says:** AP via OPB (Nov. 18, 2026): the White House pulled the nomination on Tuesday, Nov. 17, "amid growing indications she didn't have the votes needed to win Senate confirmation." This was the day before a scheduled HELP Committee vote. Cassidy had called her support for splitting combination vaccines "almost disqualifying." https://www.opb.org/article/2026/11/17/white-house-pulls-fda-nominee-heidi-overton-after-wavering-support-from-senate-republicans/
- **Why it matters:** The page was updated on Nov. 23 and the withdrawal came on Nov. 17. "We found no confirmation vote through November 20" reads as if the search was done and missed a withdrawal that was in the news.
- **Fix:**
  - statusText: "...Trump named Heidi Overton in August, and the White House withdrew the nomination on November 17, a day before the Senate health committee was to vote."
  - Ledger: change Overton's role to "Nominee (withdrawn)" and add "Withdrawn November 17, 2026."
  - Watch: replace `watch[1]` with "A new FDA nominee: none named as of [date]."
  - Register the OPB/AP article as a reference source. It fits the reference-source rules for ledger and watch items.

## 2. QUOTE / WRONG: the CDC autism-page quotation is spliced and reworded, and the event is misdated
- **Where:** `days[13]` (dateLabel July 2026, "Kennedy says he told the CDC to change its page on vaccines and autism"). The problems are in `followed`, `decided` and the CBS source label.
- **As written:** the page "now says the statement that vaccines do not cause autism is 'not an evidence-based claim because studies have not ruled out the possibility that infant vaccines cause autism.'"
- **What the source says:** The live CDC page (https://www.cdc.gov/vaccine-safety/about/autism.html, last updated July 22, 2026) has two separate statements:
  - "'Vaccines do not cause autism' is not an evidence-based claim."
  - "Scientific studies have not ruled out the possibility that infant vaccines contribute to the development of autism."

  The page's version joins two sentences with an invented "because" and changes "contribute to the development of" to "cause." That is the stronger claim, and the CDC page does not make it. None of the three attached sources (CNN, CBS, The Independent via AOL) contains the quoted string. It passes `verify-sources.js` only because the seed entry carries the same misquote.
- **Misdating:** Kennedy's statement that he "personally ordered the change" was made to the NYT about the **November 2025** edit. CBS: "later said in an interview with The New York Times that he personally ordered the change." https://www.cbsnews.com/news/cdc-website-change-vaccines-autism/ is dated **November 22, 2025**, so the source label "CBS News: ... (July 2026)" is wrong.
- **Missing context:** CNN (July 23, 2026) reports Cassidy calling the July edit HHS's "sign of good faith" on the way to his vote for Schwartz. https://www.cnn.com/2026/07/23/health/cdc-nominee-senate-help-committee
- **Fix:**
  - Quote the two sentences separately and verbatim.
  - Date Kennedy's statement November 2025. Either move the event to November 2025, or retitle it "The CDC rewrites its vaccines-and-autism page twice, in November 2025 and July 2026."
  - Correct the CBS label upstream to "(November 2025)."
  - Add Cassidy's "sign of good faith" framing.
  - Log the correction in `corrections` and fix the seed entry first.

## 3. WRONG: "moves 12 vaccines off universal recommendation"
- **Where:** `days[7].title`; `days[7].followed` ("Eleven vaccines remain universally recommended; twelve became risk-based or shared decision-making").
- **What the source says:** CIDRAP (attached) lists six moved to high-risk (RSV, hepatitis A, hepatitis B, dengue, MenACWY, MenB) and six moved to shared decision-making (rotavirus, COVID-19, influenza, meningococcal, hepatitis A, hepatitis B). Hepatitis A and B appear on both lists, and "meningococcal" overlaps MenACWY/MenB, so "twelve" counts some vaccines twice. https://www.cidrap.umn.edu/childhood-vaccines/hhs-announces-unprecedented-overhaul-us-childhood-vaccine-schedule
  - COVID-19 had already left universal recommendation in May 2025, as the event's own `decided` says.
  - The corrected NBC figure is diseases cut "from 18 to 11." NBC appended a correction saying this is the number of diseases, not shots. https://www.nbcnews.com/health/health-news/federal-judge-blocks-rfk-jr-cdc-childhood-vaccine-schedule-rcna263697
  - The seed `court-blocks-rfk-vaccine-changes` was already corrected to that figure on Oct 14.
- **Fix:**
  - Title: "A rebuilt childhood schedule cuts universally recommended vaccinations from 18 diseases to 11."
  - Followed: "Vaccines against 11 diseases remain recommended for all children; the rest became risk-based or shared decision-making."
  - Fix both upstream seeds (`vaccine-recommendations-reversed`, `rfk-cdc-strips-childhood-vaccines`), which carry the double count.

## 4. OVERSTATED (structural): one ruling is counted as two "Court ruled" actions, and one firing appears twice
- **Where:** `days[7]` and `days[11]` both carry `link.kind: court` on Judge Murphy's March 16 ruling. `days[2]` (ACIP firing, "took") and `days[11].decided` ("Kennedy had fired all 17 members...") describe the same decision. The template answer sentence, stats[1] and the link key then compute "A court ruled against six of them."
- **What the record shows:** There are five rulings: Kasubhai, Murphy, Broderick, Shah and Cooper. The method card says "Two tier-A rows describe the same schedule rebuild and the same court ruling, so they appear as one action," but a third row (`court-blocks-rfk-vaccine-changes`) on the same ruling is shown as its own action. A hostile reader will point out that the headline number counts one judge twice.
- **Fix:** Pick one of these:
  - Merge `days[11]` into `days[7]` (decision: the panel's votes plus the schedule rebuild; outcome: Murphy's stay). That makes 18 actions, 5 court.
  - Keep both, but change the answer sentence to compute distinct rulings ("Courts ruled against six of them, in five rulings"), and say in the method that the ACIP firing appears both as an act that took effect and as part of the action the court stayed.

## 5. STALE: Vaccines for Children opened COVID orders on September 23
- **Where:** `days[17]`; `watch[3]` ("HHS has given no date for opening orders, and the committee ... has not met since March").
- **What the source says:** The Washington Post via Anchorage Daily News (Sept. 24, 2026): a CDC email said "CDC has opened COVID-19 vaccine ordering for the 2026–2027 season." That was on Wednesday, Sept. 23, 27 days after approval and before last year's 40. https://www.adn.com/nation-world/2026/09/23/states-can-now-access-covid-vaccines-for-low-income-children-after-delay/
- **Fix:**
  - Add to `days[17].followed`: "The CDC opened ordering on September 23, 27 days after approval."
  - Retire `watch[3]` or mark it past.
  - Rule 4 needs revisiting too, because orders opened without any ACIP meeting (see finding 6).

## 6. OVERSTATED (by omission): the court order itself stopped ACIP from meeting
- **Where:** `days[17].followed` ("The committee whose vote moves a vaccine into the program has not met since the March ruling"); `rules[4]` ("A vaccine moves through the Vaccines for Children program only after [ACIP] votes ... The committee has not met since the March 2026 ruling"); `watch[3]`.
- **What the sources say:**
  - Reason (attached to days[11]): "Murphy also stayed further meetings of the ACIP." https://reason.com/2026/03/18/federal-judge-blocks-rfk-jr-s-arbitrary-changes-to-childhood-vaccine-policy/
  - CNN (attached to days[17]) quotes Kennedy: "the court's order has left ACIP unable to carry out its core responsibilities." https://www.cnn.com/2026/09/17/health/covid-vaccines-delayed-children
  - Orders opened on Sept. 23 with no ACIP vote, which contradicts rules[4] as an absolute statement.
- **Why it matters:** A reader who favors the administration will say the page hides that the ACIP vacuum comes from the plaintiffs' court win.
- **Fix:**
  - days[17]: "...has not met since March 16, when the court stayed its members' appointments and its further meetings."
  - rules[4]: soften to "Ordinarily a vaccine enters the program after an ACIP vote; this season's COVID orders opened on September 23 without one."

## 7. OVERSTATED (by omission): the HHS layoffs were enjoined, but the chip says "Took effect"
- **Where:** `days[1]` ("The layoffs were carried out on April 1"; chip `took`; link: "No source measures what they did...").
- **What the record shows:** Judge Melissa DuBose (D.R.I.) granted a preliminary injunction in July 2025 in New York v. Kennedy. It barred HHS from finalizing the March layoffs in the covered components. The First Circuit denied a stay on Sept. 17, 2025 (search results; Clearinghouse case 46557).
  - The page's own reference file `schwartz_pbs.txt` links the AP story "Mass layoffs at HHS were likely unlawful and must be halted, federal judge says" (pbs.org, which cannot be verified automatically).
  - "Carried out on April 1" conflates the reduction-in-force notices with final separations.
- **Why it matters:** This is a court ruling against an HHS decision that the page leaves out. A reader can fairly ask what else the "record" omits.
- **Fix:**
  - Decided: "RIF notices went out April 1."
  - Followed: add "In July 2025 a federal judge in Rhode Island found the layoffs likely unlawful and barred HHS from finalizing them in the covered agencies; the First Circuit declined to stay the order."
  - Relabel the chip `court`. This needs a tracker source first: add the ruling to `hhs-mass-layoffs-10000`.

## 8. WRONG: "No HHS statement of a reason is cited" for Marks
- **Where:** `days[0].link.text`.
- **What the source says:** CIDRAP, attached to this event, reports HHS's statement to CBS: if Marks "doesn't want to get behind restoring science to its golden standard and promoting radical transparency," he has no place at the FDA under Kennedy. https://www.cidrap.umn.edu/influenza-vaccines/ouster-top-fda-vaccine-official-prompts-concern-lawmakers-scientists
- **Fix:** "Only Marks ties his refusal to his ouster. HHS's stated reason, to CBS News, was that he did not want to 'get behind restoring science to its golden standard and promoting radical transparency.'" That quote must be confirmed against the CIDRAP text as saved. The change also gives the defending side its voice.

## 9. QUOTE: Nobel laureates' letter misquoted
- **Where:** `voices.objected[4].quote`: "lacks the credentials or relevant experience in medicine, science, public health, or administration".
- **What the source says:** The Hill (attached): "In addition to his lack of credentials or relevant experience in medicine, science, public health, or administration, Mr. Kennedy has been..." The words "lacks the" are not in the source. https://thehill.com/policy/healthcare/5031298-nobel-laureates-oppose-rfk-jr/
- **Fix:** Use "his lack of credentials or relevant experience in medicine, science, public health, or administration" verbatim.

## 10. QUOTE: Judge Cooper's words joined across a break
- **Where:** `days[14].followed`: notices cited studies that appear "either not to exist or not to support the propositions for which they are cited, a hallmark of AI-generated citations."
- **What the sources say:**
  - The New Republic (attached) gives three separate fragments: "appear either not to exist", "or not to support the propositions for which they are cited", "a hallmark of AI-generated citations." https://newrepublic.com/post/215001/judge-rfk-jr-hhs-fake-ai-studies-teen-pregnancy
  - IBTimes (attached) has "either not to exist or not to support the claims attributed to them" and separately "a hallmark of AI-generated citations." https://www.ibtimes.co.uk/judge-halts-trump-teen-pregnancy-programme-ai-citations-1817459
  - No attached source shows the comma join as continuous text.
- **Fix:** Quote the clauses separately, e.g. cited studies that appear "either not to exist" "or not to support the propositions for which they are cited," which he called "a hallmark of AI-generated citations." Better, quote the opinion itself.

## 11. QUOTE / UNSUPPORTED: "distinctly unqualified" is not in any attached source
- **Where:** `days[11].followed`: "He wrote that most members appear 'distinctly unqualified'".
- **What the sources say:**
  - The phrase is absent from the four attached sources I could read in full: NPR, CNN, NBC and STAT (all checked). Reason does not contain it either, though my saved copy may have been truncated.
  - Search results attribute the wording to the ruling as "the newly appointed members appear distinctly unqualified." The judge applied it to the new appointees as a group, not to "most members."
  - The "only six" quote does match CNN.
- **Fix:**
  - Attach a source that carries the sentence (the opinion PDF, or a fetched article) and quote it as "the newly appointed members appear distinctly unqualified."
  - Or drop the phrase and keep "only six appear to have any meaningful expertise in vaccines" (CNN).

## 12. QUOTE: Cassidy's measles quote is only partly in its sources
- **Where:** `voices.objected[0].quote`: "Now we have people dying from measles. That's going to be a terrible legacy for this administration."
- **What the sources say:**
  - Spokesman-Review/WaPo (attached): "going to be a terrible legacy for this administration," and separately "If people are dying from measles, the American people should know that." https://www.spokesman.com/stories/2026/sep/16/sen-cassidy-says-measles-surge-will-be-administrat/
  - The Guardian (attached): "a terrible legacy for this administration." https://www.theguardian.com/us-news/2026/sep/16/republican-senator-bill-cassidy-blames-trump-administration-measles-deaths-pennsylvania
  - "Now we have people dying from measles" appears in neither as fetched.
- **Fix:** Use a verbatim fragment such as "going to be a terrible legacy for this administration," or find the source that carries the full quote.

## 13. WRONG: the page misstates CMS's claim as "not real people"
- **Where:** `days[16].link.text`: "That most of them were not real people is the administration's claim, not established."
- **What the source says:** CMS calls the enrollments "unauthorized," meaning made without consumer consent (by brokers), not fictitious people. Fact sheet: "On August 31, 2026, CMS canceled approximately 315,000 enrollments covering over 760,000 individuals after confirmation that these enrollments were unauthorized." https://www.cms.gov/newsroom/fact-sheets/federal-marketplace-ffe-sbe-fp-anti-fraud-actions
  - The page also cuts that sentence at "individuals." and drops "after confirmation that these enrollments were unauthorized."
- **Fix:** "That the enrollments were unauthorized is CMS's own finding; no outside audit or court has reviewed it." Quote the full sentence, or end the quote with an ellipsis.

## 14. WRONG: "five months later" in claims[0]
- **Where:** `claims[0].found`: "He removed all 17 members five months later."
- **What the record shows:** Cassidy announced the commitment when he announced his vote (STAT, attached: "When announcing his vote to confirm Kennedy"). That was early February 2025, and the vote was Feb. 13. The firing was June 9, 2025, about four months later. The seed `rfk-cdc-strips-childhood-vaccines` has the same error.
- **Fix:** "He removed all 17 members four months after his confirmation." Fix the seed too.

## 15. WRONG: "The 22 projects stopped"
- **Where:** `days[3].followed`: "The 22 projects stopped; some final-stage contracts were allowed to finish."
- **What the source says:** HHS's release counts the final-stage contracts inside the 22: "some final-stage contracts (e.g., Arcturus and Amplitude) will be allowed to run their course ... In total, this affects 22 projects worth nearly $500 million." It describes "cancellation and de-scoping." https://www.hhs.gov/press-room/hhs-winds-down-mrna-development-under-barda.html
- **Fix:** "The wind-down affects 22 projects worth nearly $500 million; some final-stage contracts, including Arcturus and Amplitude, were allowed to run their course, and no new mRNA projects will start." Retitle: "HHS winds down 22 mRNA vaccine projects worth nearly $500 million."

## 16. WRONG: "A month after the FDA approved"
- **Where:** `days[17].followed`.
- **What the record shows:** The event is dated Sept. 16 and the approval was Aug. 27, so 20 days had passed. CIDRAP (attached) puts the gap at 27 days as of Sept. 23. The seed says "a month later" too.
- **Fix:** "Three weeks after the FDA approved..."

## 17. WRONG: Reuters' sourcing described inaccurately, with a relevant omission
- **Where:** `days[15].decided`: "Reuters later reported, citing three sources including a Pennsylvania official..."
- **What the source says:** Reuters (via Hawaii Tribune-Herald, attached) cites "three sources familiar with the situation" for Kennedy's request. A separate "Pennsylvania official ... who is close to Shapiro" is the source for the CDC staff having accepted the state's count. Reuters also reports Schwartz "agreed with Kennedy's directive and implemented it without objection," which the page leaves out while quoting Schwartz among the defenders. https://www.hawaiitribune-herald.com/2026/09/04/nation-world-news/kennedy-asked-to-remove-pennsylvania-measles-death-from-cdc-tally-sources-say/
- **Fix:** "Reuters later reported, citing three anonymous sources, that he personally asked CDC Director Erica Schwartz to remove them, and that she did so without objection."

## 18. STALE: Diamantas is reported as acting commissioner, not just "expected"
- **Where:** `ledger[fda].now[1]` (term "Expected to take over in May 2026"; gap "That he took the post is reported as expected, not confirmed").
- **What the source says:** AP via OPB (Nov. 18): the FDA is "being led on acting basis by Kyle Diamantas." The same AP story calls him a friend of Donald Trump Jr. (URL in finding 1).
- **Fix:** Term: "Acting since May 2026." Drop the gap and cite the OPB/AP story as a reference source.

## 19. STALE: Bhattacharya is shown as still running the CDC
- **Where:** `ledger[nih].now[0].term` ("also acting CDC director from February 2026"); `ledger[cdc].now[2].term` ("From February 2026, while also NIH director").
- **What the record shows:** Schwartz was confirmed Aug. 5, 2026 (roll call 220, saved), so his acting role ended by then. As written, a reader sees him still holding both posts.
- **Fix:** "Acting CDC director, February to August 2026."

## 20. VOICE (tilt): confirmation votes appear only for current holders
- **Where:** The ledger template renders `h.vote` only for `now` holders. No `before` holder carries a vote.
- **Why it matters:** The page shows Kennedy 52-48, Makary 56-44 and Bhattacharya 53-47, but no predecessor's margin. That suggests the current picks were unusually contested.
  - From memory (verify on senate.gov before using): Becerra was confirmed 50-49 in March 2021 and Califf 50-46 in February 2022, both narrower than or comparable to Kennedy's vote. The CDC predecessors had no votes, which the page already explains.
- **Fix:** Add the Senate roll calls for each Senate-confirmed predecessor as reference sources, saved under `references/`. Alternatively, show no margins for anyone.

## 21. VOICE (tilt): controversy appears only on the current side of the ledger
- **Where:**
  - `ledger[fda].now[0].background` ("He resigned in May 2026 after a rocky tenure, the AP reported").
  - `ledger[hhs].now[0].background` (the "Do I? No." exchange).
  - versus `ledger[hhs].before[2]` (Price, "February 10 to September 29, 2017", no reason given).
- **What the sources say:**
  - The saved Miller Center text, Price's own cited source, says he "came under scrutiny for using government funds for personal travel. Under pressure from President Trump, Price resigned" (`references/who-runs-public-health/price_mc.txt`).
  - The page puts the medical-degree exchange on Kennedy, but three of the four HHS predecessors (Becerra, Azar, Burwell) also had no medical degree, and the law requires none.
- **Fix:**
  - Add Price's resignation reason from his own cited source.
  - Either cut "Do I? No." or note in the panel that three of the four predecessors were not physicians either.
  - Keep "rocky tenure" only with an equivalent treatment of predecessors.

## 22. VOICE (omission): the President's August 2026 vaccine order is missing
- **Where:** `days` (absent); `days[18].link.text` ("MMR was never removed from the childhood schedule"); `take[2]`.
- **What the record shows:**
  - On Aug. 10, 2026, Trump signed an executive order calling for the combined MMR vaccine to be split into three single shots and for childhood shots to be spaced out (CIDRAP and Axios, from search results).
  - The page's own reference text `overton_pbs.txt` mentions "his recent vaccine order that sought to split the combined measles, mumps and rubella (MMR) vaccine into three separate immunizations — against the advice of medical groups."
  - A seed candidate exists: `white-house-draft-eo-vaccines-autism-childhood-schedule` (audit tier C).
- **Why it matters:** In a page asking who runs public health, a presidential order on MMR next to a measles row that says "MMR was never removed" is the omission a critic will find first. "MMR was never removed" is also our own assertion, and none of the row's three attached sources supports it. The seed entry cites the CRS report for it.
- **Fix:**
  - Add the order as a record action (likely "Took effect" or "On his watch," following the audit).
  - Attach the CRS source to the MMR sentence, or attribute it: "MMR remains universally recommended (CRS)."

## 23. OVERSTATED: claims[4] answers a claim about infection with data on hospitalization
- **Where:** `claims[4]`.
- **What the record shows:** Kennedy's claim, verified in the HHS release, is that the vaccines "fail to protect effectively against upper respiratory infections like COVID and flu." The page's "found" cites a 2025-26 study measuring emergency or urgent-care visits and hospitalization, not infection. That study postdates his August 2025 statement. A hostile reader will call this a straw rebuttal. (The capital "These" is also an unbracketed alteration.)
- **Fix:** Retitle the "found" as "The CDC's own later study found this season's shot cut the risk of COVID emergency or urgent care visits by 50 percent and of hospitalization by 55 percent; it did not measure infection." Or rest the rebuttal on Bill Moss's quoted statement alone. Use "[T]hese".

## 24. VOICE: the take misstates a fact on the page
- **Where:** `take[1]`: "the results are studies kept out of print and coverage ended with no documented way back."
- **What the record shows:** `days[12]` itself says the CDC study "was published instead in JAMA Network Open on June 23." Opinion may judge, but it should not contradict the record.
- **Fix:** "...studies kept out of the agencies' own journals (one was published elsewhere months later) and coverage ended with no documented way back."

## 25. UNSUPPORTED: two lines in days[13] rest on no attached source
- **Where:** `days[13].followed`: "More than twenty years of studies of millions of children have found no link. The American Medical Association condemned the change."
- **What the sources say:** Neither claim appears in the three attached sources (CNN, CBS, AOL/Independent, all fetched). CBS has Mandy Cohen saying "There is overwhelming evidence that vaccines do not cause autism."
- **Fix:** Use the Cohen quote with attribution, or attach a source for the AMA statement. Otherwise cut both.

## 26. VOICE (selection): the page does not say how its 19 actions were chosen
- **Where:** The template's method card, "Where the labels come from."
- **What the record shows:** The audit (`appointee-audit/hhs.tsv`) sorted 61 HHS entries: 10 A, 24 B, 7 C, 20 D. The page uses all 10 A rows but only 8 of the 24 B rows and 3 of the 7 C rows. Left out are, among others, the NIH grant cancellations (`nih-grants-cancelled-694`), FoodNet and food-safety inspections, pandemic-preparedness defunding, the $1 billion Medicaid pause and the USPSTF appointments.
  - The NIH grant cancellations involved a court ruling and, I believe, a partial Supreme Court stay. I have not verified the stay. If true, it is a case where the administration won on appeal, and leaving it out tilts the court count.
- **Fix:** Add a method line, e.g. "The record shows every tier-A row and the B and C rows that concern the four posts' core decisions; [N] other audited entries are not shown." Or add the omitted court-tested rows.

## 27. NIT: Zerhouni gap note contradicts its own source
- **Where:** `ledger[nih].before[2].gap`: "His degrees are not stated in the sources we hold."
- **What the source says:** The saved bio (`zerhouni_bio.txt`) opens "NIH Director, Elias A. Zerhouni, M.D."
- **Fix:** Background: "...Radiologist (M.D.)." Drop the gap.

## 28. NIT: "several are on appeal" is not supported
- **Where:** The template method card: "Courts ruled at the preliminary stage in most of these cases ... and several are on appeal."
- **What the record shows:** Only the Murphy appeal is sourced on the page. Search results show a Sept. 25, 2026 notice of appeal in State of Illinois v. Vought (the $600 million case), apparently from a July order (unconfirmed). I found no appeal of Kasubhai's ruling, and the $10 billion freeze was withdrawn by HHS.
- **Fix:** "...and the vaccine ruling is on appeal."

## 29. NIT: Shah's injunction was partial
- **Where:** `days[10]`.
- **What the record shows:** The Mar. 12, 2026 order "grants in part and denies in part" the motion (Georgetown litigation tracker listing). "No money was withheld" is not in the two sources I read (Sun-Times and Courthouse News).
- **Fix:** "preliminary injunction, granted in part, March 12, 2026." Source the no-money claim or cut it.

## 30. NIT: scope of the Kasubhai relief
- **Where:** `days[6].followed`: "a judge voided the declaration."
- **What the record shows:** Search results (Health Affairs, Ropes & Gray) describe the permanent injunction as covering the plaintiff states.
- **Fix:** "...voided the declaration and barred HHS from enforcing it in the 22 plaintiff states." Confirm the exact scope against the opinion.

## 31. NIT: who fired Monarez, and whether a reason was given
- **Where:** `days[4].title` ("Trump fires CDC Director Susan Monarez"); `days[4].link.text` ("The tracker entry cites no statement of the White House's reason").
- **What the sources say:**
  - The page's own AP reference (`bhatt_cdc_pbs.txt`) says "Kennedy abruptly fired then-CDC Director Susan Monarez."
  - Its ledger cites AP that "Trump administration officials said she was not aligned with the president's agenda."
- **Fix:** Title "Monarez is fired as CDC director, and three top officials quit." Have the link text point to the ledger's stated reason.

## 32. NIT: Cassidy's political context
- **Where:** `hero.quote`, `claims[0]`, `voices.objected[0]`.
- **What the record shows:** Cassidy is the page's lead voice. CNN, attached to `days[13]`, notes he "lost his reelection bid this year after President Donald Trump endorsed a rival." A critic will say the page leans on a motivated senator without saying so.
- **Fix:** Add "who lost his 2026 primary after Trump endorsed a rival" to one role line.

## 33. NIT: "Four agencies inside the Department"
- **Where:** `hero.deck[0]`.
- **What the record shows:** The four posts are the department itself plus the CDC, FDA and NIH. Two record actions (CMS, ACF) come from agencies outside the ledger.
- **Fix:** "The department and three of its agencies decide..."

## 34. NIT: Monarez's term start
- **Where:** `ledger[cdc].now[0].term`: "July 29 to August 27, 2025."
- **What the source says:** AP (saved, `monarez_fired_pbs.txt`): "She was sworn in on July 31." July 29 was the confirmation date.
- **Fix:** "July 31 to August 27, 2025."

## 35. NIT: teen-pregnancy case caption
- **Where:** `days[14].link.text`: "Minnesota v. HHS."
- **What the source says:** TNR's linked docket is captioned *Hennepin County, Minnesota v. U.S. Department of Health and Human Services*.
- **Fix:** Confirm the caption and court (D.D.C.?) from the docket, then use it.

---

## Sources I could not verify, and why
- **Blocked or failed fetch (WebFetch and fetch-article.js):**
  - Politico (Apr. 4, 2025, rehiring): `claims[3]` rests on it.
  - Inc./AP (Marks).
  - Maryland Matters (Kasubhai).
  - Philadelphia Inquirer (Kennedy's exact X wording "may even have been", and the CDC note "available information does not establish...").
  - The Washington Post (Monarez; COVID study).
  - The New York Times (FDA studies; Nobel letter URL).
  - The Hill (Marks).
- **Fetched but incomplete:**
  - HHS layoff fact sheet: the FDA 3,500, CDC 2,400 and NIH 1,200 figures were not in the saved text.
  - Reuters via Hawaii Tribune-Herald: the HHS "false and misleading" line was not found.
  - Guardian (Sept. 14): "added two 2026 deaths without saying where" was not found.
  - NBC (CDC databases): "33 of the 38" and "On December 2 only one had resumed" were not found; they may be in AJMC, which I did not fetch.
- **Not attempted (search cap):**
  - Senate PSI minority report PDF; MedPage Today; Colorado Sun; Capitol News Illinois; CalMatters; Healthcare Dive.
  - ABC ($600 million); KFF; CRS IN12684; C&EN; Ars Technica (×2); CIDRAP (COVID study); NBC (COVID study, ×2); AJMC; JHU; CNN (Moderna).
  - Pfizer; WTVB; Fortune; NBC (CMS); U.S. News (Reuters and NYT pickups); Raw Story; NPR (teen pregnancy diversion); CourtListener docket; KFF.
- **Not verifiable by any automated means:** pbs.org (answers 202 to everything). This affects the ledger's AP facts on Monarez, O'Neill, Bhattacharya's CDC role, Schwartz, Makary, Diamantas and Overton. I read the saved copies, and they match the ledger except where noted above.
- **reuters.com:** answers 401 to everything. Reuters facts were checked through the syndicated copies only.

## Overall verdict
The page is not ready to publish as it stands. With the fixes above it could be. Most problems are repairable line edits, but four go beyond copy-editing:

1. **The headline count overstates court losses.** One ruling is counted as two "Court ruled" actions, and the same firing appears twice (finding 4). It is a structural flaw in how actions are defined from audit rows, and it inflates the most prominent number on the page.
2. **The status box and watch list missed developments before the page's own update date:** the Overton withdrawal on Nov. 17 and VFC orders opening on Sept. 23. The VFC row and the rules also leave out that the court itself stayed ACIP's meetings. "Where it stands" is the first thing a hostile reader will check.
3. **The quote check passes on the seed entries, not the sources.** At least five quotations fail at the source level: the CDC page, Cooper, Nobel, Cassidy, and "distinctly unqualified." Two seed entries carry wrong counts (the schedule's "12 vaccines" and "five months later"). The page inherits errors from the tracker that `verify-sources.js` cannot see, so the seed entries need correcting first, as the repo's own "check one level deeper" rule says.
4. **The ledger tilts the comparison.** Senate margins and controversies appear only for current holders, and a presidential MMR order the page's own reference text mentions is missing. Each choice is small on its own, but together they undercut the page's central promise that it does not grade anyone.

The method (chips, reference sources, labeled take) is sound, and the measles and CDC-database rows are handled with real care. Once the seed corrections, the double count, the staleness and the quote splices are fixed, the page should hold up.
