# Hostile fact-check: who-runs-homeland-security (as of 2026-11-25)

Data: `deep-dives/src/data/who-runs-homeland-security.json`. Template: `src/pages/who-runs-homeland-security.astro`. Findings run from most to least severe. Paths like `days[2]` are indexes into the JSON arrays. "Ref" means the saved copy under `references/who-runs-homeland-security/`.

---

## 1. WRONG: the Comans event says the court does not name Noem. It names her and finds she knew the information was false.

- **Path:** `days[2].events[0].who`
- **As written:** "DHS and DOGE officials, during Secretary Kristi Noem's tenure; the court names \"the highest levels of DHS\" and Elon Musk, not Noem"
- **What the source says:** Comans v. EOP, ECF 86 (E.D. Va., Oct 13, 2026), https://storage.courtlistener.com/recap/gov.uscourts.vaed.578359/gov.uscourts.vaed.578359.86.0_1.pdf (fetched and read).
  - "These facts establish that high-ranking government officials, including then Secretary of DHS Kristi Noem and Elon Musk, engaged in a coordinated public relations campaign to impugn the personal and professional integrity of Ms. Comans."
  - Section vii is headed "February 11, 2025, Statement by DHS Secretary Noem and Corey Lewandowski to Blogger Laura Loomer." It finds "Ms. Noem, Mr. Lewandowski, and officials at FEMA and DHS knew this information was false at the time it was provided."
  - USA Today, one of the row's own sources, is headlined "Judge rules Elon Musk, Kristi Noem spread false info."
- **Why it matters:** Any reader of the opinion can show the page misread its own primary source. The error also understates the Secretary's role, which undercuts the ledger's claim to precision.
- **Fix:**
  - Set `who` to: "Secretary Kristi Noem, her adviser Corey Lewandowski and DOGE's Elon Musk; the court finds Noem and Lewandowski gave a blogger information they knew was false."
  - Optionally add to `followed`: "The court found that Noem and Lewandowski gave the blogger Laura Loomer information that, apart from the firing itself, was 'entirely false,' and knew it."

## 2. QUOTE / UNSUPPORTED: the hero quote, and its attribution to Karen Evans, appear in neither of its cited sources.

- **Paths:** `hero.quote.text`, `hero.quote.lead`, `hero.quote.sources`. This is the page's most prominent quote, and it names an official.
- **As written:** "submitted the 11,383 figure first and then worked backwards to figure out how to support it." The lead says this is about "how Karen Evans, then acting FEMA administrator, set the target."
- **What I checked:**
  - **CNBC/Reuters** (https://www.cnbc.com/2026/09/12/us-judge-rules-that-trump-plan-to-halve-fema-workforce-violated-law.html): no "worked backwards" and no Evans. It says "FEMA projected its staffing levels ... at 11,383," so it puts the figure on FEMA, not on Evans by name.
  - **The Hill** (fetched with fetch-article): no "worked backwards" and no Evans.
  - **UPI**, also cited on `days[7]`: neither.
  - **The Epoch Times:** paywalled; only the opening paragraphs were readable.
  - **Exact-phrase web search:** no results.
  - The quote's only home is the tracker entry `judge-rules-trump-plan-cut-fema-half-illegal-signal-messages`, which cites the same outlets.
- **Fix:** Get the Illston opinion (AFGE v. Trump, N.D. Cal., Sept 11, 2026), or the Washington Post story the wires credit, and cite it on the hero quote. Until then, swap the hero quote for one the attached sources do carry: "Frankly, the FEMA staffing plan number appears as if pulled from thin air." UPI and The Hill both carry it. Remove Evans's name from `hero.quote.lead`.

## 3. OVERSTATED / UNSUPPORTED: the "1,300%" claim is "checked" against an NPR story about a different, earlier figure.

- **Path:** `claims[5].found` and `.sources[1]`
- **As written:** The claim is DHS's January 2026 "1,300% increase." `found` reads: "NPR reported that the underlying data does not support the figure."
- **What the source says:** NPR, published October 10, 2025 and never modified (https://www.npr.org/2025/10/10/nx-s1-5565146/..., title verified by curl). It is headlined "White House claims 'more than 1,000%' rise in assaults on ICE agents, data says otherwise." It examined a White House claim from three months earlier and found "about a 25% rise in charges for assault against federal officers through mid-September."
  - The DHS release of January 8, 2026 (fetched) computes its own figure: "1,347%," 275 assaults against 19, for January 20 to December 31, 2025 against the same period of 2024. NPR never looked at that figure.
- **Fix:**
  - Rewrite `found`: "NPR found in October 2025 that court records showed about a 25 percent rise in assault charges, not the 'more than 1,000%' the White House then claimed. We hold no independent check of the January figure."
  - Or drop the row.
  - Also cut "as federal immigration officers were shooting people repeatedly" from `detail` (see finding 15).

## 4. WRONG: the planes row says three planes came from Daedalus. Its sources say five. It also contradicts the ledger on when Mullin took over.

- **Paths:** `days[10].events[0].title`, `.decided` and `.who`. Compare `ledger[0].now[1].term`.
- **As written:**
  - Title: "DHS buys five planes, three from a firm whose chairman gave to her PAC."
  - `decided`: "three of them from Daedalus Aviation, the New York Times reported."
  - `who`: "Secretary Markwayne Mullin took over March 25."
- **What the sources say:**
  - **The New Republic** (fetched): "it wasn't the only plane deal DHS made to the corporation ... It also bought two 17-year-old 737s ... All five of those planes were bought on Noem's last morning."
  - **Daily Beast** (fetched): "buy five luxury jets from her political donor ... The no-competition contract for the fleet went to the Northern Virginia company chaired by ... William Walters."
  - The seed entry's own title is "DHS Bought Five Planes From Her PAC Donor's Firm."
  - **Mullin's swearing-in:** the page's own ref `cbs-mullin-sworn.txt` says he "was sworn in ... on Tuesday ... March 24, 2026," and the ledger says "Sworn in March 24, 2026." TNR and the Daily Beast say March 25. DHS's line, "before Secretary Mullin was sworn in," fits a March 24 morning purchase and a swearing-in later that day.
- **Fix:**
  - Title: "On Noem's last day, DHS buys five planes from a firm whose chairman gave to her PAC."
  - `decided`: "DHS bought five planes from Daedalus Aviation on Noem's last morning, the New York Times reported."
  - `who`: "DHS under Secretary Kristi Noem, on her last morning; Markwayne Mullin was sworn in later on March 24."
  - Correct the seed tracker entry too. Both its summary and its keyFacts say "Mullin took over March 25" and "the day before Mullin took office."

## 5. WRONG / UNSUPPORTED: "three of its five largest posts."

- **Path:** `hero.deck[0]`
- **As written:** "three of its five largest posts have been run for long stretches by acting officials."
- **Problem:** No source on the page ranks DHS posts by size. The five posts in the ledger were chosen because of their statutes, not their size. CISA is one of DHS's smaller components; TSA, the Coast Guard and USCIS are each far larger. A hostile reader can disprove the claim with the DHS budget-in-brief.
- **Fix:** "three of the five posts below have been run for long stretches by acting officials."

## 6. STALE / WRONG: "No appeal had been reported" on the student-visa rule. The government appealed.

- **Path:** `days[17].events[0].link.text`
- **As written:** "No appeal had been reported by November 20."
- **What the source says:** Nixon Peabody, November 18, 2026 (https://www.nixonpeabody.com/insights/alerts/2026/11/17/federal-court-vacates-dhs-rule-replacing-duration-of-status-for-f-j-and-i-nonimmigrants).
  - "The government appealed the preliminary injunction to the US Court of Appeals for the First Circuit."
  - "the First Circuit placed the government's appeal of the September 14 preliminary injunction in abeyance for 30 days."
  - It adds that DHS "may separately appeal the November 16 decision."
- **Fix:** "The government appealed the September injunction; the First Circuit put that appeal on hold on November 13, and the November 16 vacatur supersedes it. No appeal of the final judgment had been reported by November 20."

## 7. WRONG date, unstated preliminary posture and a stale appeal note on the ICE-tracking ruling.

- **Paths:** `days[12].date` and `.events[0].followed`, `.link.text`, `.decided`, `.title`; also the seed entry's date
- **As written:**
  - "On April 18, 2026, the judge found ..."
  - "The government was expected to appeal."
  - Title: "A judge rules Noem and Bondi violated the First Amendment."
  - `decided`: "Noem took public credit for the removals."
- **What the sources say:**
  - **Date:** The Clearinghouse docket (https://clearinghouse.net/case/47820/) lists the memorandum opinion granting the preliminary injunction as ECF 34, dated **April 17, 2026**. A separate injunction order followed on May 5. Engadget (fetched) says the order was filed "on Friday," which was April 17; April 18 is the date of the Verge and Engadget stories.
  - **Posture:** The Verge (fetched) says it was "a preliminary injunction."
  - **Appeal:** The docket shows **no appeal**. The court denied the government's motion to dismiss on August 4, and discovery is under way.
  - **Noem's credit:** Engadget says the *lawsuit* cites Noem posts that "demanded and took credit for the removal of these apps." That is an allegation in the complaint. The Verge credits the Facebook takedown boast to Bondi.
- **Fix:**
  - Change the date to 2026-04-17.
  - Set `link.text` to: "U.S. District Judge Jorge L. Alonso, Northern District of Illinois, April 17, 2026, a preliminary injunction applying NRA v. Vullo. The government did not appeal; the court denied its motion to dismiss on August 4."
  - In `decided`, change "Noem took public credit" to "Bondi publicly took credit, and the suit says Noem's posts 'demanded and took credit for' the removals."
  - Title, optionally: "...ruled likely to have violated..." That would match how the Venegas and Streever rows describe their preliminary posture.

## 8. OVERSTATED (suspect 2): at a glance, "Court ruled" counts two rulings the Supreme Court has stayed in the department's favor.

- **Paths:** the template `answer` (line 63) and the `stats[1]` label (line 74); `days[3]` and `days[4]` chips
- **As written:** "A court ruled against ten of them," and the stat "10 / Ruled against by a court."
- **Ruling on the chips:**
  - **Inside each row,** the text makes the stay clear enough:
    - Third country: "the Supreme Court lets it go on" in the title; "has stayed it, so the policy is in effect" in the link.
    - SAVE: "the Supreme Court puts it back"; "the later ruling favors the administration."
  - **On the hero** it is not clear. The headline number and the answer sentence count both as losses, with no qualifier. For SAVE, the Supreme Court found the government "likely to reverse the District Court's holding" (per curiam, https://www.supremecourt.gov/opinions/25pdf/26a308_pok0.pdf, fetched). For D.V.D., the Court granted certiorari on whether the district court even had jurisdiction (docket 26-426, fetched). A hostile reader will say the page counts two Supreme Court wins as losses.
  - Several of the ten are also preliminary: Alonso, Contreras, Martinez-Olguin and Beaverstock's temporary stay.
- **Fix:**
  - Give the build a `stayed: true` flag on the two rows.
  - Compute the answer as: "A court ruled against ten of them, though the Supreme Court has since stayed two of those rulings in the department's favor."
  - Relabel the stat "Ruled against by a court (2 since stayed by the Supreme Court)."
  - Optionally render the chip on those two rows as "Court ruled · stayed."

## 9. VOICE (structural): the "before" columns list only Senate-confirmed predecessors, while the "since 2025" columns list every acting head.

- **Paths:** `ledger[0].before`, `ledger[1].before`, `ledger[2].before`; the stat "People who have led FEMA since January 2025" (template line 75); `take[0]`
- **Problem:** Each current column shows the full churn of actings and withdrawn nominees. Each predecessor column shows only confirmed heads. That asymmetry makes the current era look uniquely unstable, which the page never establishes. The page's own references show acting service before 2025:
  - `dhs-gaynor.txt`: "On January 11, 2021, Peter T. Gaynor was designated as the Acting Secretary of Homeland Security." Gaynor was also acting FEMA administrator in 2019, per `ledger[1].before[1]`.
  - `eenews-evans.txt`: Fenton "has previously served as acting administrator during transition periods between administrations."
  - The secretary column omits all of the 2019-2021 acting secretaries.
  - CISA's column omits the 2020-2021 acting director.
- **Fix:** Either
  - add the pre-2025 acting heads, with a `gap` note where they are not in held references; or
  - relabel each `beforeLabel` to "The Senate-confirmed heads before" and add a one-line note per post, for example: "Acting officials also led the department between confirmed secretaries, among them Peter Gaynor in January 2021."

  Either way, qualify `take[0]` ("for most of that time ... run by acting officials") so it does not imply the pattern is new.

## 10. Hamilton dispute (suspect 4): attributed fairly, but one-sided, and the "no official body" line ignores the Senate vote.

- **Path:** `ledger[1].now[4].dispute`, `.background`
- **Ruling:**
  - **Attribution is accurate.** Udvardy's words match `ucs-hamilton.txt` and `eenews-hamilton.txt`, and Montano's paraphrase matches `ij-hamilton.txt`.
  - **Only one side appears.**
    - Both voices are critics. UCS is an advocacy group whose same statement calls every acting FEMA head, and Mullin, "unqualified"; the page does not say so.
    - The held references contain the other side and the page leaves it out. E&E: "Hamilton is likely to get full Republican support in the Senate, along with some Democrats who appreciated his past defense of FEMA." Criswell, his Biden-era predecessor: "I have cautious optimism." Insurance Journal (Bloomberg): emergency managers "found that he approached the job with curiosity and collegiality, winning over some veteran disaster experts."
  - **The "no official body" line is contestable.** "None of the sources we hold reports that a court or any official body has decided the question." A hostile reader will answer that the Senate, the body that passes on nominees, confirmed him 51-47.
- **Fix:**
  - Replace the last sentence with: "The Senate confirmed him 51-47; none of the sources we hold reports that a court has ruled on the question, and none argues the case that he meets the requirement."
  - Add one supportive line from the references: Criswell's "cautious optimism," or E&E's expectation of bipartisan support.
  - Identify UCS as an advocacy group.
- **NIT in the same card:** `background` says "Vice president at Longview International Technology Solutions from August 2025." E&E says "from August 2025 to last month," which means April 2026. Change it to "August 2025 to April 2026."

## 11. STALE: the grant-conditions and voter-interview rows omit appeals, and the injunction has expired.

- **`days[16].events[0].link.text`** (Judge Ali's grant ruling):
  - DHS moved for a stay pending appeal on October 22 and went to the D.C. Circuit, No. 26-5368.
  - Ali denied the stay on October 26, saying the motion "does not even attempt" to show likely success.
  - Sources: Brennan Center and Democracy Docket court filings, found by search (https://www.democracydocket.com/wp-content/uploads/2026/09/2026-10-26-Order-denying-motion-for-stay-pending-appeal.pdf). I did not open the PDFs, so confirm them before citing.
  - **Fix:** add "The government has appealed; Judge Ali denied a stay on October 26."
- **`days[19].events[0]`** (Martinez-Olguin's voter-interview injunction):
  - The district court denied a stay on October 29. The Ninth Circuit denied the government's emergency stay on October 30 (No. 26-7139), and rehearing en banc was denied over a seven-judge dissent (court documents and MLex, found by search).
  - The injunction ran "through Election Day," November 3, so it is no longer in force.
  - **Fix:** add "The Ninth Circuit refused to stay it on October 30. By its terms it expired on Election Day." Confirm the en banc order before citing it.
- **`meta.statusText`:** "barred its voter-fraud field interviews" reads as current. Change to "barred its voter-fraud field interviews through Election Day."
- **`watch[0]`:** argument is set for **December 9, 2026** (docket 26-426, fetched: "SET FOR ARGUMENT on Wednesday, December 9, 2026"). Use the date and cite https://www.supremecourt.gov/docket/docketfiles/html/public/26-426.html.
- **`watch[1]`:** The Record (https://therecord.media/cisa-losapio-nomination-trump, Nov 19) says a committee vote is likely after the Thanksgiving recess, and a floor vote could come in the lame-duck session. The Guardian (Nov 23, fetched) reports Republicans lost control of Congress on November 3, so confirmation after January would need a new Senate. That deadline is the real watch item; add it.

## 12. STALE (suspect 3): the ad-campaign row's audit note predates the November 23 correction, and the row omits the IG referral.

- **Path:** `days[9].events[0]`; source row `appointee-audit/dhs.tsv`, `noem-fired-dhs-ad-scandal`
- **What is stale:** The audit row's note still says the "Summary says the Noem-White House contradiction 'triggered her firing'; sources do not state the reason for the firing." Both halves are out of date:
  - the seed was corrected on 2026-11-23;
  - it now quotes NBC's administration official giving the ad campaign as one listed reason.
- **Ruling:** Tier B ("Link not established") is still right. An anonymous official's list is not an authoritative tie. Refresh the note only; do not re-tier.
- **Omission:** The row says "No official finding ties the contracts to a specific wrong" and stops there. The tracker's `doj-criminal-investigation-lewandowski-dhs-contracts-ig-referral` (Oct 22, 2026) reports that the DHS inspector general referred an inquiry to DOJ, one that "stems from questions about how a $220 million advertising contract was awarded" (NBC).
- **Fix:**
  - Append to `link.text`: "The DHS inspector general has referred an inquiry into how the contract was awarded to the Justice Department, NBC reported in October; that is an investigation, not a finding."
  - Add that tracker id to the row.
  - Update the TSV note.

## 13. Suspect 1: "Official finding" on the GAO report and on the DOJ court filing.

- **Ruling:** Both fit the page's own definition, which is template line 32: "the department's own inspector general, the government's own court filing, or an auditor such as GAO."
- **GAO (`days[20]`):** Defensible. The link text already notes that GAO is "Congress's auditor" and not the department. Verified against gao.gov:
  - 11 warehouses, "about $1.07 billion," more than $20 million in nonrecoverable costs, 7 to be sold, DHS's agreement, and the August 31, 2027 date are all on the product page.
  - Two items are **not** on the product page: the quoted sentence "ICE has wasted funds on unsuccessful detention initiatives..." and the $707 million figure. Confirm both in the report PDF.
  - "in a plan Noem backed" is not GAO's. The page names no source for it, so attribute it ("CBS reported").
- **DOJ filing (`days[11]`):** The filing is an admission, not a "finding." The Guardian (fetched) confirms "Plaintiff is a dual citizen of the United States and Mexico" was filed on Friday, November 20, in a motion to dismiss.
- **Fix:** Rename the chip from "Official finding" to "Officially confirmed," which reads correctly for an IG report, a GAO report and a government admission alike. Alternatively, keep "Official finding" and render "Government concedes" for the filing row.
- **NIT:** the Morales García title says agents "send" him to Mexico, while the government says he went voluntarily. The link text discloses this, so it can stand.

## 14. UNSUPPORTED: vote tallies and dates in the ledger that no held reference contains.

The method says these panels rest on the reference documents. These do not:

- **`ledger[2].before[0].vote`, Saldaña "55-39":** `hsgac-saldana.txt`, `wh-saldana.txt` and the other ICE references give no tally. **Fix:** add a roll-call reference or drop the tally.
- **`ledger[0].before[2].term`, Kelly "Confirmed January 20, 2017":** `dhs-kelly.txt` says only "Secretary of Homeland Security, 2017 – 2017." **Fix:** "Secretary in 2017," or add a source.
- **`ledger[2].before[1].term`, Easterly "Confirmed July 12, 2021, unanimously":** `itpro-easterly.txt` (dated July 13) gives neither the date nor "unanimously." A voice vote is not a recorded unanimous vote. **Fix:** "Confirmed July 2021," or add a source and use "by voice vote" if that is what it says.
- **`ledger[2].before[0]`, Krebs "Sworn in June 15, 2018; the agency's first director" (NIT):** `bio-krebs.txt` says that swearing-in was "as the Under Secretary for the predecessor of CISA, the National Protection and Programs Directorate." **Fix:** "First director, from the agency's creation in 2018 until November 2020; sworn in June 15, 2018, as under secretary of its predecessor directorate."
- **Gaynor's vote (NIT):** `reed-gaynor.txt` has "81-8," which the page omits while showing votes for others. Add it for consistency.

## 15. VOICE: verdicts in our voice outside the take.

- **`claims[5].detail`:** "DHS made the claim as federal immigration officers were shooting people repeatedly." This frames DHS's claim with an insinuation. **Fix:** delete the sentence, keeping the Guardian count elsewhere if wanted.
- **`days[8].events[0].title`:** "DHS halts FEMA disaster travel during the shutdown, though disaster money was available." The "though" clause rebuts DHS in the headline, while the link text admits "no court has ruled." **Fix:** "DHS halts FEMA disaster travel during the shutdown, with $7 billion in disaster money untouched by the lapse."

## 16. VOICE / balance: the hazard-grant row omits that Mullin undid Noem's sign-off policy.

- **Path:** `days[6].events[0]`
- **Source:** The held reference `eenews-hamilton.txt` (E&E, May 12, 2026) says Mullin "has abolished a Noem policy that slowed the release of disaster aid."
- **Problem:** A ledger that compares holders, yet records the current holder's corrective act nowhere, tilts against him.
- **Fix:** Add to `followed`: "Her successor, Markwayne Mullin, abolished the policy, E&E News reported." This needs a tracker-sourced citation, or a note that the source is a reference document, since references are limited to the ledger, rules and watch.

## 17. NITs

- **`rules[5].body`, "Two rulings on the record rest on it":** at least four rest on the Administrative Procedure Act. Illston's reservist holding was "arbitrary and capricious" (The Hill, fetched), Ali's grant ruling is an APA vacatur, and the D.V.D. vacatur is too. **Fix:** "Several rulings on the record rest on it, among them..."
- **`voices.objected[1]`, Peters quote:** "You're in no classified document..." is not in the CNN article (fetched), which carries other Peters lines. The other cited source, Courthouse News, returned 403. Verify it there, or swap in a CNN line such as "You've not been forthcoming with me or this committee."
- **`voices.defended[4]`, FEMA spokesperson:** the quote is in The Hill (verified) but **not** in CNBC. Drop CNBC from that quote's sources.
- **`days[7].events[0].who`:** "the reporting does not say which secretary ordered it." The December 2025 plan falls in Noem's tenure, and `eenews-evans.txt` says Evans "communicated with Noem and her advisers Corey Lewandowski and Kara Voorhies using Signal." Consider "during Secretary Noem's tenure; no source names who set the target."
- **`days[11]` versus `days[22]`:** the Guardian (Nov 23) says ProPublica found "more than 170 US citizens" detained in the first nine months. That is consistent with 506 over 20 months; no change needed.

---

## Sources I could not verify, and why

- **Hero quote ("worked backwards"):**
  - The Epoch Times (theepochtimes.com/...-6086843) is paywalled past its first paragraphs.
  - The Washington Post, which the wires credit with the court papers, was not fetched.
  - The Illston opinion itself is not attached.
- **Courthouse News** (courthousenews.com/dhs-nominee-mullin-mystifies...): 403, so the Peters quote is unconfirmed.
- **Mediaite** (planes): 403. TNR and the Daily Beast were read instead.
- **SecurityWeek and Harvard HIO:** 403. I relied on Yahoo (the Plankey vote) and Nixon Peabody (the visa appeal).
- **The D.C. Circuit and Ninth Circuit filings** in finding 11 were found by search and not opened.
- **GAO report PDF:** not fetched, so the quote "ICE has wasted funds..." and the $707 million figure are unconfirmed. The product page lacks both.
- **ecf.dcd.uscourts.gov** (Streever opinion): not fetched. No report of an appeal turned up, but appeal status after the 14-day stay is unknown; check the docket.
- **Chutkan injunction (`watch[4]`):** appeal and stay status could not be established from search.
- **ICE custody deaths (`days[22]`):** no November tally found. The October calendar-year count (31 or more in 2026) roughly fits the 60-61 figure, but I could not confirm it.
- **reuters.com, pbs.org and ftc.gov:** none is cited on this page.

## Verdict

Not ready as is, but the faults are fixable rather than structural, with one exception.

- **Blocking errors:**
  - The Comans "not Noem" line contradicts the court opinion (finding 1).
  - The hero quote is not in its cited sources (finding 2).
  - The 1,300% claim is "checked" against an NPR story about a different number (finding 3).
  - The planes row miscounts its own sources' planes (finding 4).

  A hostile reader would find each of these in minutes, and each is in a high-visibility slot.
- **Stale or overstated:**
  - The student-visa and ICE-tracking rows describe appeals wrongly (findings 6 and 7).
  - The headline count of "court ruled against" includes two Supreme Court wins for the department (finding 8).
- **The one structural problem** is the ledger's asymmetry (finding 9). Every acting head since 2025 is listed against only Senate-confirmed predecessors, so the layout implies instability the text never claims. Fix it in the build, not row by row.
- **Hamilton dispute:** fairly attributed, but it needs the other side, which the held references already contain, and a correction to the "no official body" line (finding 10).
- **Labels:** the chip labels (suspect 1) and the ad row's B tier (suspect 3) hold up on the page's own definitions. Only the wording and the audit note need refreshing.

## Short summary

The four blockers are findings 1-4: the Comans "who" line contradicts the opinion, which names Noem; the hero quote's sources do not contain it; the NPR "check" covers a different, earlier figure; and the planes row says three planes came from Daedalus where its sources say five, while contradicting itself on Mullin's start date. Next come the stale appeal statements on the student-visa and ICE-tracking rows (with a one-day date error on the latter) and the headline "court ruled against ten" count, which includes two rulings the Supreme Court stayed. The one structural issue is the ledger listing only confirmed predecessors against every current acting head. Rulings on the four suspects: the "Official finding" chip fits its definition (rename it "Officially confirmed" if you want it to read cleanly for a DOJ admission); the stays are clear row by row but not in the hero; the ad row's tier B stands but its audit note is stale and the IG referral is missing; and the Hamilton dispute is accurate but one-sided. The page can be ready after these fixes.
