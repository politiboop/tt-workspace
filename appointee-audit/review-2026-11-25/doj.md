# Hostile fact-check: Who Runs Justice (deep-dives/src/data/who-runs-justice.json, src/pages/who-runs-justice.astro)

Reviewed November 25, 2026. JSON paths refer to `src/data/who-runs-justice.json`, which `scripts/build-who-runs-justice.cjs` generates, so every fix belongs in the build script or in the seed entry, followed by a regeneration. I confirmed the known context: Blanche was confirmed 50-49 at 4:17 a.m. on August 8, 2026 (roll call 230; Collins and Murkowski voted nay, McConnell did not vote) and was sworn in on August 10 (`references/who-runs-justice/rc-blanche-ag.txt`, `blanche-ag-bio.txt`). Bondi's 54-46 vote (Feb 4, 2025), Blanche's 52-46 deputy vote (Mar 5, 2025) and Reitz's 52-46 vote (Mar 26, 2025, vote 147) also match the saved roll calls.

---

## 1. WRONG + OVERSTATED: the Don Lemon arrests are mislabeled "Court ruled", and the appeals step is misdescribed

- **Path:** `days[7].events[0].decided`, `.link.kind = court`, `.link.text`, `.title`
- **As written:** Bondi directed the arrests "after a federal magistrate judge declined to approve them citing 'lack of evidence,' and the chief federal appeals court judge rejected the prosecutor's appeal." The chip is "Court ruled," and the link text reads "The courts acted first: a magistrate judge declined the complaint and the appeal was rejected before the arrests."
- **What the sources say:**
  - The review of the magistrate's refusal came from **Chief U.S. District Judge Patrick Schiltz** of the District of Minnesota, not from an appeals-court chief judge.
  - A three-judge **Eighth Circuit panel** then declined to order the warrants signed. One judge on that panel, **L. Steven Grasz**, wrote that he believed probable cause had been established. Source: Yahoo, "Appeals court declines to order judge to sign arrest warrants against Don Lemon, others," https://www.yahoo.com/entertainment/celebrity/articles/appeals-court-sees-probable-cause-183646388.html (fetched).
  - The arrests then followed a **grand jury indictment filed January 29**, per search results (Jurist, NBC "pleads not guilty"). I did not fetch those pages.
  - No court has ruled against the arrests or the charges.
- **Why it matters:** "Court ruled" means a court ruled against the decision. Here the courts declined an earlier complaint, and a grand jury then indicted. A hostile reader will point to the omitted indictment and the concurrence.
- **Fix:**
  - Change `link.kind` to `took`, since the department's own act is the outcome and the announcement and indictment are its documents. Or use `unlinked`. Do not use `court`.
  - Rewrite `decided` to: "Bondi announced the arrests of four people, including the two journalists, over a January 18 immigration protest at a St. Paul church. A magistrate judge had earlier declined to approve a complaint, citing 'lack of evidence'; Chief U.S. District Judge Patrick Schiltz upheld that refusal, and an Eighth Circuit panel declined to order the warrants signed, one judge writing that probable cause had been shown. A grand jury then returned an indictment."
  - Attribute "Bondi directed." The tracker rests it on an unnamed source who described her as "enraged."
  - With this relabel, the "court" count, the answer sentence and the stats all drop by one. They recompute on their own.

## 2. STALE + OVERSTATED: the Adani dismissal was granted in August, and the judge found the pledge did not drive it

- **Path:** `days[16].events[0].followed`, `.link.text`
- **As written:** "The judge must still approve the dismissal." Link: "No source shows the pledge was the reason."
- **What the sources say:** On August 10, 2026, Judge Garaufis dismissed the fraud counts against Gautam and Sagar Adani (and Vneet Jaain) **with prejudice**. He reserved the FCPA and obstruction counts that involve non-appearing co-defendants.
  - He questioned whether the $10 billion pledge played a role and **concluded it did not influence the decision**.
  - He also called the process "highly unusual" and said it had "irregularities."
  - He named **Principal Associate Deputy Attorney General R. Trent McCotter** as the "sole architect" of the dismissal. McCotter worked with Adani's lawyers without the case prosecutors.
  - He wrote that "No one should mistake" the ruling for agreement with the decision.
  - Source: ThePrint, https://theprint.in/economy/us-court-permanently-dismisses-criminal-case-against-gautam-adani/3011686/ (fetched). The Reuters headline was confirmed at https://www.ctvnews.ca/business/article/us-judge-dismisses-criminal-case-against-indian-billionaire-adani/, but the body did not load.
- **Why it matters:** As written, the page invites the inference that the pledge bought the dismissal. The judge who examined that question concluded otherwise. Leaving that out is the tilt a hostile reader will lead with.
- **Fix:**
  - Update the tracker entry `doj-drops-adani-fraud-charges-10-billion-pledge` first, with a sourced URL from the seed.
  - Then set `followed` to: "On August 10, 2026, Judge Garaufis dismissed the fraud counts with prejudice. He said he was satisfied the investment pledge did not influence the decision, but called the department's process 'highly unusual' and said Principal Associate Deputy Attorney General Trent McCotter worked with Adani's lawyers without the prosecutors on the case."
  - Keep the `unlinked` chip. Change the link text to: "The judge examined the pledge and found it was not the reason; the department gave prosecutorial discretion as its reason."
  - Consider adding the Garaufis finding to McCotter's ledger entry (`ledger[1].now[1]`). He is the acting deputy, and that is now a court's description of his conduct.

## 3. OVERSTATED: the New Jersey ruling was stayed pending appeal, and the page never says so

- **Paths:** `days[9].events[0].followed` and `.link.text`; `hero.quote.lead`; `meta.statusText`; template stat "U.S. attorney appointments on the record a court ruled unlawful"
- **As written:** "the judge ruled the replacement team unlawful too." The page does not mention a stay.
- **What the source says:** "I believe that a stay of this decision is appropriate to ensure a speedy appeal." Brann stayed his opinion pending appeal to the Third Circuit and declined to dismiss the charges. Source: New Jersey Globe, March 9, 2026, https://newjerseyglobe.com/judiciary/judge-says-trump-admins-tripartite-u-s-attorney-structure-is-unlawful/ (fetched). This exact case fits the brief's definition of an overstated "Court ruled."
- **Fix:**
  - Add to `followed`: "He stayed his ruling pending appeal to the Third Circuit and did not dismiss the charges."
  - In `meta.statusText`, change "Judges have ruled ... were serving unlawfully" to "... were serving unlawfully; the New Jersey ruling is stayed pending appeal, and the Virginia ruling is on appeal."
  - Bring the stay source in through the seed entry. The seed `nj-us-attorney-triumvirate-disqualified` has only 3 sources and no updatedDate.
  - The seed also has its own error: a keyFact says Habba "was disqualified for lack of prosecutorial experience." She was disqualified under the appointment statutes (CRS LSB11345). Fix that in the tracker.

## 4. OVERSTATED: the ICE-tracking ruling was a preliminary injunction, not a final finding of a violation

- **Path:** `days[13].events[0].title`, `.followed`, `.link.text`; `rules[3].body`
- **As written:** "A judge rules Bondi and Noem violated the First Amendment ..."
- **What the source says:** "Judge Alonso granted the plaintiffs ... a preliminary injunction." Source: The Verge, April 18, 2026, https://www.theverge.com/policy/914619/trump-administration-violated-first-amendment-ice-tracking (fetched with fetch-article.js). Clearinghouse lists the case as ongoing (https://clearinghouse.net/case/47820/, search result only). I found no report of an appeal, so "was expected to appeal" can neither be confirmed nor retired.
- **Fix:**
  - Change the link text to: "U.S. District Judge Jorge L. Alonso, Northern District of Illinois, preliminary injunction, April 18, 2026, applying NRA v. Vullo. No final judgment; no appeal is reported in the sources we hold."
  - Retitle the event: "A judge blocks Bondi and Noem from pressing Facebook and Apple over ICE-tracking tools, finding they likely violated the First Amendment."
  - Separately, `followed` cites Apple's letter about **ICEBlock**, which is not either plaintiff's app. Add "a different app" so it does not read as part of this case.

## 5. WRONG / OVERSTATED: the white-collar figures are misdated, and "three of every four declined" is not TRAC's

- **Path:** `days[11].events[0].title`, `.followed`, and the date `2026-03-31`
- **As written:** "Prosecutors decline three of every four white-collar referrals, the lowest rate on record." "U.S. attorney offices now prosecute 24 percent ..." "In March 2026, of 939 white-collar referrals disposed of, 620 were closed without prosecution."
- **What the source says:**
  - TRAC report 760 was **published May 23, 2025**. It says the prosecution rate "fell to just 24 percent" **in FY 2025**, which began October 1, 2024, in the Biden administration. It does not say three of four referrals were declined. The rest are not all declinations.
  - The page's own March 2026 numbers give 620/939 = **66 percent** closed without prosecution, which contradicts "three of every four."
  - "Lowest" is a fair inference: TRAC says the rate was 30 to 50 percent from FY1986 to FY2024. Source: https://tracreports.org/reports/760/ (fetched).
- **Fix:**
  - Retitle: "Prosecutors file charges on a quarter of white-collar referrals, the lowest share TRAC has recorded."
  - `followed`: "In fiscal 2025, a year that began under Biden, U.S. attorney offices prosecuted 24 percent of white-collar referrals, below the 30 to 50 percent range TRAC recorded from 1986 to 2024. ... In March 2026, 620 of 939 referrals disposed of were closed without prosecution."
  - Fix the same claim in the seed title `white-collar-prosecutions-record-low-24-percent-referral-rate` ("Decline Three of Every Four").
  - Keep the "On their watch" chip.

## 6. OVERSTATED: the execution-methods change was a directive, not adopted methods

- **Path:** `days[14].events[0].title`, `.followed`, `.link.text`
- **As written:** Title "The department adds firing squads, electrocution and gas to federal execution methods." Followed: "Firing squads, electrocution and gas asphyxiation became approved federal methods."
- **What the source says:** The press release says the department "Directed BOP to expand the execution protocol to include additional manners of execution such as the firing squad." It does not mention electrocution or gas. It also says the department has authorized seeking death against 44 defendants, nine of them personally authorized by Blanche. Source: DOJ, April 24, 2026, https://www.justice.gov/opa/pr/justice-department-takes-actions-strengthen-federal-death-penalty (fetched). Search results show no finalized revised BOP protocol.
- **Fix:**
  - Title: "The department directs the Bureau of Prisons to add firing squads and other methods to federal executions."
  - `followed`: "The report directs the Bureau of Prisons to expand its protocol to include methods such as the firing squad, electrocution and gas; no revised protocol, and no execution by those methods, is in the record. Blanche has personally authorized seeking death sentences against nine people."
  - "Took effect" can stay for the directive itself, but only if the text claims nothing beyond the directive.

## 7. QUOTE: "client list" was the Fox host's phrase, not Bondi's

- **Path:** `claims[0].claim` and `.note`
- **As written:** A "client list" was "sitting on my desk." The note reads "Her words quoted, as the tracker records them."
- **What the source says:** Host John Roberts asked about the client list. Bondi answered, "It's sitting on my desk right now to review." A DOJ spokesperson later said she meant the whole case file. Source: Fox News, "Bondi says Epstein client list 'sitting on my desk right now,'" https://www.foxnews.com/politics/bondi-says-epstein-client-list-sitting-my-desk-right-now-reviewing-jfk-mlk-files (search result, not fetched).
- **Fix:**
  - `claim`: Asked about Epstein's client list, she said: "It's sitting on my desk right now to review."
  - `who`: "Bondi, to Fox News, February 21, 2025". Drop "paraphrased."
  - Source the Fox URL through the seed entry `trump-fires-bondi-attorney-general-epstein`, and fix that seed's phrasing too.
  - `found` says the department "admitted Epstein did not maintain a 'client list.'" Change it to: "In July 2025 the department and FBI said their review found no client list." Use the attached NBC article, which describes the July memo.

## 8. UNSUPPORTED + VOICE: "no administrative misconduct" is unsourced, and the IG's renovation findings are left out

- **Path:** `claims[5].detail`; `days[10].events[0].followed`
- **As written:** "the inspector general found no grounds for a criminal referral and no administrative misconduct."
- **What the sources say:**
  - CNBC's headline is "Fed watchdog finds renovation failures, but no grounds for criminal referral." It reports that "management and oversight failures contributed to major cost overruns." It does not say "no administrative misconduct." Source: https://www.cnbc.com/2026/09/30/fed-inspector-general-report-powell-trump.html (fetched).
  - The OIG summary page reports construction costs rising from $921 million to $2.018 billion and "insufficient" governance. It makes seven recommendations, and the Board concurred with all of them. It does not mention misconduct. Source: https://oig.federalreserve.gov/reports/board-eccles-1951-renovation-construction-costs-sep2026.htm (fetched; full PDF not read).
- **Why it matters:** The page keeps the half of the IG report that helps Powell and drops the half that does not.
- **Fix:**
  - `claims[5].detail`: "... On September 30 the inspector general found no reasonable grounds to believe a federal crime had occurred, while finding that management and oversight failures contributed to major cost overruns."
  - Add the same clause to `days[10].events[0].followed`.
  - Remove "no administrative misconduct" from the seed keyFact too, unless the PDF says it.

## 9. STALE: Hoffman no longer "still faces state felony charges"

- **Path:** `days[8].events[0].followed`
- **As written:** Hoffman "has not been convicted and still faces state felony charges."
- **What the source says:** On August 11, 2026, a Maricopa County judge dismissed the Arizona fake-electors case without prejudice, so prosecutors may refile. Source: KJZZ, "A judge dismissed Arizona's fake electors case. But Mayes can still refile charges," https://www.kjzz.org/text/politics/2026-08-11/a-judge-dismissed-arizonas-fake-electors-case-but-mayes-can-still-refile-charges (fetched). The article does not name Hoffman, but he was one of the 11 electors indicted.
- **Fix:** "One, Arizona state Sen. Jake Hoffman, was indicted in 2024 as an alleged fake elector; that case was dismissed without prejudice in August 2026, and he was never convicted." Update the seed `doj-felons-gun-rights-restored` first.

## 10. STALE: the voter-roll tally is now 27 losses

- **Path:** `days[22].events[0].title`, `.followed`
- **As written:** "Judges rule against the department in all 26 of its voter-roll suits that reached a final ruling" (ProPublica, October 16).
- **What the source says:** The page's own seed `doj-civil-rights-division-gutted` (update of November 6, citing CBS) says the division filed 31 suits "and the department has lost 27 of them so far." Judge Carter's October 28 order says "none of the 26 decided."
- **Fix:** Add "By November 6, CBS News counted 27 losses of 31 suits." Carry the CBS Dhillon-resignation URL, which `days[4]` already cites. Update the seed `doj-voter-roll-lawsuits-0-for-5`, whose title still says 0-for-26.

## 11. WRONG: the Comey seashell event garbles the sequence of Blanche's takeover

- **Path:** `days[15].events[0].decided`
- **As written:** "Blanche had taken over the department weeks after Trump fired Bondi."
- **What the sources say:** Blanche became acting AG the day Bondi was fired (April 2). The **indictment** came weeks later. Sources: NBC ref `nbc-bondi-fired.txt`; seed: "took over the DOJ in an acting capacity and signed the new charges weeks later."
- **Fix:** "The indictment came weeks after Trump fired Bondi and Blanche took over as acting attorney general."

## 12. WRONG (attribution) + OVERSTATED: the Civil Rights Division event

- **Path:** `days[4].events[0].who`, `.decided`, `.followed`
- **As written:** The event is under "Assistant Attorney General Harmeet Dhillon," and the decisions include "The division froze civil rights litigation in January 2025." Followed: "By May 2025 more than 70 percent of its attorneys, over 250 lawyers, had left."
- **What the source says:** NPR reports that "Some 250 attorneys — or around 70% of the division's lawyers — have left or will have left the department in the time between President Trump's inauguration and the end of May," and that Dhillon was confirmed "in April." The January freeze therefore predates her. Source: NPR, "70% of the DOJ's Civil Rights Division lawyers are leaving because of Trump's reshaping," May 19, 2025, https://www.npr.org/2025/05/19/g-s1-66906/trump-civil-rights-justice-exodus (fetched with fetch-article.js; WebFetch timed out).
- **Fix:**
  - `who`: "The Civil Rights Division, under acting leadership until April 2025 and then Assistant Attorney General Harmeet Dhillon."
  - `followed`: "About 250 attorneys, roughly 70 percent, had left or were set to leave by the end of May 2025, NPR reported."

## 13. OVERSTATED: the desegregation event shows something that happened before the announcement as a consequence of it

- **Path:** `days[20].events[0].followed`, `.link.text`
- **As written:** The September 24, 2026 announcement is followed by: "In DeSoto Parish ... months after its order ended, the district stopped accepting new transfer applications."
- **What the source says:** The seed says the DeSoto order was ended **in January** (2026), and the transfer change came "a few months later." Both happened before the September 24 announcement.
- **Fix:** "Earlier in the year, after a court ended DeSoto Parish's order at the department's request, the district stopped accepting new transfer applications." Keep it framed as one district, and as an earlier case rather than a result of the announcement.

## 14. VOICE (tilt): the ATRC event leaves out the allegation and the real plot

- **Path:** `days[18].events[0].title`, `.decided`, `.followed`
- **As written:** "...a permanent resident never charged with a crime is deported." The only stated grounds are that the department "used classified information to establish that Zada is an alien terrorist."
- **What the seed says** (`alien-terrorist-removal-court-first-use-ever-nazira-haji-zada-deported`, citing the DOJ release, CBS and Military.com):
  - The department alleged she supported a plot by her son and son-in-law to carry out a mass shooting on Election Day 2024.
  - "That underlying plot was real: both men were arrested in October 2024, and her son was sentenced to 15 years."
- **Why it matters:** Leaving this out makes the record read as advocacy.
- **Fix:** Add to `decided`: "The department alleged she supported a plot by her son and son-in-law, both arrested in October 2024, to carry out an Election Day mass shooting; her son was sentenced to 15 years." Keep "never criminally charged."

## 15. VOICE (structural tilt): the ledger compares the two sides on different terms

- **Paths:** `ledger[*].now[*]` vs `ledger[*].before[*]`; template ledger subhead (lines 179-186) and `vote()` (line 73, rendered only on `now` holders)
- **The subhead's promise:** It says the ledger shows "what their official biographies say they brought."
- **What the current holders get:**
  - Senate vote margins. Only current holders have `vote`, so readers see "Confirmed 50-49" for Blanche and no margin for any predecessor.
  - Third-party verdicts:
    - the NYC Bar's "unfit" (`ledger[0].now[1].background`);
    - Martin's "Stop the Steal" rally and his board seat at a January 6 defendant-fundraising group (`ledger[3].now[0].background`);
    - "no prosecutorial experience" quotes for Martin, Habba and Halligan;
    - the confirmation horse-trading over the anti-weaponization fund.
- **What the predecessors get:** None of this. No vote margins, no critics, no controversies, though several were confirmed on contested votes and drew comparable criticism.
- **Why it matters:** The page says it does not grade anyone, but this asymmetry grades.
- **Fix, one of the following:**
  - (a) Move votes, critics' letters and confirmation deals into a separate, labeled "Confirmation" line, and give every holder one, predecessors included, sourced from senate.gov roll-call pages saved to `references/`. [NEEDS SOURCE for each predecessor's vote. Do not fill from memory.]
  - (b) Strip third-party assessments from `background` and keep it strictly to official bios, leaving the critics to the Voices section.
- **Either way:** Keep the Rosen and Reitz "lists no prosecutor service" lines. They are the even-handed part.

## 16. VOICE: tracker titles rendered on the page carry unsupported verdicts

- **Where:** Template lines 297, 343 and 479 render `trackerTitles` as "Tracker entry →" labels.
- **"DOJ Weaponization Against Political Opponents"** (`doj-weaponization`): a verdict label on the Halligan event, in what reads as our voice.
- **"Trump Fires AG Pam Bondi Over the Epstein Debacle..."** (`trump-fires-bondi-attorney-general-epstein`): it asserts a cause the attached NBC sources do not.
  - NBC (April 2): Trump didn't think she had "executed on his vision."
  - NBC (August 8): he "had become frustrated with Bondi over the lack of action from the DOJ against his political foes."
  - The seed's own summary lists three "factors."
- **"70% of DOJ Civil Rights Division Attorneys Are Gone..."**: NPR said "have left or will have left."
- **Fix:** Retitle in the tracker, for example "Trump Fires Attorney General Pam Bondi and Installs His Former Defense Lawyer as Acting AG" and "Trump's Justice Department Pursued His Critics: Comey, James and Others." Then run `node sync-tracker-titles.js` in deep-dives.

## 17. STALE / OMISSION: Essayli's first ruling and the Supreme Court posture

- **Paths:** `ledger[2].now[2].how`; `days[23].events[0].decided`; `watch[0]`; `watch[1]`
- **First omission:** The page leaves out that Seabright ruled **in 2025** that Essayli was unlawfully acting and **allowed** him to stay on as first assistant. CBS LA, in the ledger's own reference: "Seabright made a similar ruling last year while Essayli was serving as acting U.S. Attorney. The court allowed Essayli to continue to serve as first assistant U.S. attorney after U.S. Attorney General Pam Bondi named him to the position" (`references/who-runs-justice/cbs-la-essayli.txt`).
  - Why it matters: without it, the 2026 ruling reads as a first rebuke rather than a reversal that followed new appellate law.
  - Fix for `how`: "... then, after Judge Seabright ruled in 2025 that he could not serve as acting U.S. attorney but could remain first assistant, kept him in that post, CBS reported."
- **Supreme Court posture:**
  - Search results show the SG's petitions in the Chattah (Nevada) and Sarcone (N.D.N.Y., No. 26-348) cases. The brief in opposition in No. 26-348 was filed November 2: https://www.supremecourt.gov/DocketPDF/26/26-348/431478/20261102115150497_26-348%20-%20Brief%20in%20Opposition.pdf (search result, not fetched).
  - I found no cert decision. "Weighing" is still accurate.
  - A December 4 conference date appears in only one low-quality source; do not use it.
- **`watch[1]`:** I could not confirm whether Seabright's order took effect on November 23. Keep "has not been confirmed," but re-check before publishing.

## 18. STALE: the Fourth Circuit has already heard argument

- **Path:** `watch[2].text`; `days[6].events[0].followed`
- **As written:** "argument was set for September 2026."
- **What the sources say:** Bloomberg Law's docket listing (search result) shows argument held on September 15, 2026, before Judges Floyd, Diaz and Richardson. No decision has been reported (IBTimes, search result).
- **Fix:** "The Fourth Circuit heard argument on September 15, 2026; no decision has issued." Source it through the seed when available. The Bloomberg and Courthouse News pages were paywalled or returned 403, so these are unverified.

## 19. OMISSION: the third Comey case is missing from the record and the watch list

- The seed `judge-maurene-comey-firing-illegal-back-pay` itself notes that the ruling "came hours before the department's third criminal case against her father was unsealed" (October 26, 2026). The tracker has an entry for it: `comey-charged-third-time-sealed-information-2016-leak`.
- Search results describe a criminal information over a 2016 disclosure and a pending motion to dismiss on statute-of-limitations grounds.
- The page's account of Blanche's tenure stops short of this.
- **Fix:** Add the entry as a seed and an event (likely `unlinked`, or `took` for the filing itself), or add a watch item. Otherwise state in Method why it is excluded.

## 20. VOICE: the Powell event title states the pressure as fact

- **Path:** `days[10].events[0].title`
- **As written:** "A judge quashes Pirro's subpoenas to the Federal Reserve as pressure on Powell, and the probe is dropped."
- **What the judge wrote:** Boasberg wrote that "A mountain of evidence suggests" pressure, and that the justifications were "pretextual."
- **Fix:** "A judge quashes Pirro's subpoenas to the Federal Reserve, finding the government's reasons pretextual, and the probe is dropped."

## 21. VOICE / UNSUPPORTED: the statute-of-limitations claim in the Fulton event is in our voice

- **Path:** `days[12].events[0].decided`
- **As written:** "The statutes of limitations for any 2020 election crimes have expired."
- **What the seed says:** It is the county's argument, and Ray "noted the statute of limitations had passed."
- **Fix:** "The county argued, and Judge Ray later noted, that the statutes of limitations for 2020 election crimes had passed."

## 22. NIT: "None sets a qualification" is too broad

- **Path:** `hero.rule`
- **As written:** "None sets a qualification."
- **The problem:** A hostile lawyer will cite 28 U.S.C. 545, the residency requirement for U.S. attorneys. It is not in the references; check it before relying on it.
- **Fix:** Use the narrower wording `rules[0]` already has: "None names a degree, a field or any experience."
- **Also:** `hero.rule` states facts but carries no `ruleSources`. Add the statute references, or keep pointing to the ledger as it does now.

## 23. NIT: gaps the page's own sources already close

- **Bondi's last day** (`ledger[0].now[0].gap`): the gap says "The pages we hold give the month she left, not the day." But `claims[0]` cites NBC "(April 2, 2026)" and says flatly "Trump fired her on April 2, 2026." The saved NBC text says Trump announced it "Thursday," and April 2, 2026 was a Thursday. Remove the gap, or make `claims[0]` match it.
- **Habba's exit** (`ledger[2].now[1].gap`): The page's own CRS reference dates the trial-court ruling to **August 21, 2025**. The Guardian's "December" refers to the appellate affirmance and her exit. Replace the "accounts differ" gap with: "A trial court ruled against her in August 2025; the Third Circuit affirmed in December, and she left the post."
- **"Left December 2025"** (`ledger[2].now[1].term`; `days[9].decided`): the Guardian reference says she "stayed on as a senior adviser at the justice department." Change to "left the U.S. attorney's post in December 2025."

## 24. NIT: template copy

- **Voices subhead** (template lines 360-363):
  - It calls the defenders "a U.S. attorney." The defender is Essayli, whom a court found unlawfully serving and whose title is first assistant.
  - It calls Dhillon "the head of the Civil Rights Division." She resigned November 5.
  - Fix: "a first assistant U.S. attorney" and "the then-head of the Civil Rights Division."
- **Method** (line 451): It says the labels come from "our appointee audit, an internal review ... (not yet published)," and that "No action here is labeled higher than its audit tier." A reader cannot check either claim.
  - Fix: publish the audit's row list, or drop the tier-ceiling claim from the published page.

## 25. NIT: smaller items

- **Exodus event** (`days[6].events[1].followed`): "its Appellate Section" does not say which division's section. The seed cites a February 19 DOJ filing.
- **Reflecting Pool event** (`days[19].decided`): the charges against the four were dropped in stages. Hearn's went on July 31 and three more around August 4, per the Washington Examiner source. "and dropped the charges" reads as all at once.
- **McCotter's ledger term** (`ledger[1].now[1]`): Garaufis identified him as **Principal Associate Deputy Attorney General** in May 2026. That fills part of the "before rejoining DOJ in 2026" gap, if sourced.

---

## Sources I could not verify, and why

- **reuters.com** answers 401 to everything. Reuters material is cited only through syndications (Yahoo, AOL, U.S. News, NBC wire), which I did not individually fetch.
- **pbs.org** cannot be verified automatically. It is not cited on this page, though one search hit was PBS.
- **Paywalled:**
  - Bloomberg Law: the Fourth Circuit argument and Essayli coverage. Search snippets only.
  - Courthouse News: returned 403.
  - washingtonpost.com: `days[16]` source[1], not checked.
- **theverge.com** blocks WebFetch. I fetched it with fetch-article.js; the headline matches.
- **npr.org** timed out on WebFetch. I fetched the civil rights piece with fetch-article.js; the headline matches, and the date in the URL matches the ID.
- **Federal Reserve OIG full report (PDF):** not read. Only the summary page.
- **Supreme Court docket 26-348 PDF:** search result only.
- **Not individually fetched:** most of the roughly 100 tracker-source URLs. I checked claims against the seed entries' text and against the saved references, and fetched the sources behind the highest-risk lines: Lemon, Adani, NJ stay, ICE, TRAC, firing squads, Fed IG, NPR civil rights, the WTOP/CNN demotion quote, and KJZZ.
- **The Brann hero quote** was confirmed verbatim in `references/who-runs-justice/cbs-nj-trio.txt`. The Currie description of Halligan was confirmed in `nbc-halligan-ruling.txt`, and "The president said he fired Siebert" in `cbs-halligan-sworn.txt`.

## Overall verdict

**Not ready. Fixable, but it has two structural problems as well as line errors.**

**Line errors.**
- These would embarrass the page:
  - The Lemon chip and the misdescribed appeals step.
  - The Adani event, which says the judge must still approve a dismissal he granted three months ago, and which leaves out his finding that the pledge was not the reason.
  - The New Jersey ruling, presented without its stay.
  - The ICE ruling, presented as final when it was a preliminary injunction.
  - The white-collar figure: a Biden-overlapping fiscal-year statistic from May 2025, presented as "now" and inflated to "three of every four."
- **The Bondi "client list" quote** is misattributed.
- **The fixes cascade:** each one changes a count, and the answer sentence and stats recompute.

**Structural problem 1: the ledger compares the two sides on different terms.**
- Current holders get vote margins, critics' verdicts and confirmation politics. Predecessors get clean official bios.
- That undercuts the page's central promise not to grade anyone.

**Structural problem 2: staleness.**
- The record is built from seed entries that are themselves months behind on several items: Adani, Hoffman, the voter-roll count, the Fourth Circuit, the third Comey case.
- It needs a dated recheck pass immediately before publication, not just a regeneration.

**The chip system holds up once the corrections are made.** The take is properly confined, and most quotations trace cleanly.
