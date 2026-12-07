# When Root Cause Analysis Stops at Blame

We like to talk about root cause analysis at work. We draw fishbone diagrams, map out processes, and trace the sequence of events that brought a system down. Then a person appears at the end of that sequence, and suddenly the investigation feels finished.

An employee ran the wrong command. A team missed another deadline. People keep quitting. Each observation gives us somewhere to start. When we turn it into a verdict, we miss the conditions that made the outcome possible, predictable, or hard to recover from.

**The harder question belongs to whoever has the authority to change those conditions. What could we change so that the next person in the same situation has a better chance of succeeding?**

## How root cause analysis works

Root cause analysis (RCA) is a structured investigation into what happened, which conditions contributed, and what changes could reduce recurrence or harm. A **symptom** is the problem you observe, such as a service outage. An **immediate trigger** is the event that set it off, such as a command sent to the wrong environment. **Contributing conditions** explain how the trigger could lead to that outcome. They might include an unclear interface, permissions broader than the job requires, and a recovery procedure nobody has tested. Several conditions can matter at once. [HSE investigation workbook][hse] · [OSHA incident investigation guidance][osha]

1. **Define the problem in observable terms.** Specify what happened, when, who was affected, and how it differed from normal. “Voluntary departures doubled on the evening shift after the schedule changed” gives investigators something they can check.
2. **Reconstruct events with the people who did the work.** Use records, logs, and interviews to build a timeline. Ask what information and options people had at the time. Compare the written procedure with how the work actually gets done, including what usually keeps the same problem from occurring.
3. **Test several plausible explanations.** A fishbone diagram can help a team generate hypotheses. Repeatedly asking why can uncover deeper conditions. Both tools depend on evidence. Ask what would weaken each explanation, and look for comparable shifts, teams, or incidents that help distinguish competing accounts. Record what remains uncertain.
4. **Choose actions that address the mechanism.** If one routine mistake can produce widespread harm, consider changing defaults, limiting access, or adding a safeguard that catches the mistake before it propagates. Training can address a demonstrated skills gap. A reminder alone leaves a missing safeguard in place.
5. **Assign ownership and check the result.** Give each action an owner and a review date. Track whether it was implemented, whether the outcome improved, and whether the change created new problems. If the evidence still points to the same failure, reopen the investigation. [HSE investigation workbook][hse] · [Institute for Healthcare Improvement, RCA² and the Action Hierarchy][ihi]

A fair response to misconduct can be necessary. The organization still needs to understand the conditions that allowed harm to occur or recur. [OSHA incident investigation guidance][osha]

## What changes when we keep asking why

### When a team starts losing people

Imagine that departures rise after evening coverage is cut. Leadership launches an engagement survey and schedules a retreat. The survey could help if managers follow up on what workers report. The investigation would also look at whether the timing lines up with mandatory overtime, last-minute schedule changes, pay differences, or a change in supervision. Compare shifts and hear from people who stayed as well as people who left. If the strongest evidence points to understaffing, restore coverage or reduce the workload, then track overtime and voluntary departures. Ask whether the extra work simply moved to another shift. [WHO, *Mental health at work*][who]

### When a reliable employee starts missing deadlines

Imagine that a reliable analyst misses three deadlines after two managers begin assigning urgent work. A performance improvement plan can document expectations, but in this case each manager still expects their request to come first. A private conversation and a review of assignments could establish where priorities conflicted, whether the workload was feasible, and what support would help. The employee can raise a personal issue if they choose. If conflicting priorities explain the delays, give one manager responsibility for resolving them and review whether work now ships on time. [WHO, *Mental health at work*][who]

### When one command brings down a service

Imagine that an engineer intending to clear test data runs the command in production. Reconstruct how they chose the environment and why a routine account could perform a destructive action there. Two similar interfaces, broad privileges, and an untested restore procedure would point to different fixes. Make production unmistakable, require separate authorization for destructive operations, and run a restore drill. The drill tells you whether the last line of defense works when someone makes a mistake again. [Institute for Healthcare Improvement, RCA² and the Action Hierarchy][ihi]

### When longer sentences become the default response

Start by specifying the outcome. If the question is why U.S. incarceration grew over the decades reviewed by the National Research Council, sentencing and release policies are part of the answer. If the goal is to prevent violence, ask what additional safety a longer sentence delivers and what other interventions can achieve. The Council found that adding time to already-long sentences had little marginal effect on crime reduction. A randomized Chicago study found that young people offered a summer jobs program had 43% fewer violent-crime arrests over 16 months than the control group, about four fewer arrests per 100 youth. That result measures arrests for a particular program and population. A city considering a similar program could track arrests alongside victimization and other measures of safety. [National Research Council, *The Growth of Incarceration in the United States*][nrc] · [Sara B. Heller, *Science*][heller]

### When a city clears an encampment

A city can clear a block in a morning. To learn whether its response reduced homelessness, officials need to know where the people who lived there went and whether they remained housed. Residents and outreach teams can identify barriers such as an unaffordable deposit, a shortage of accessible units, or a shelter placement that splits up a household. In HUD’s randomized Family Options Study of families recruited from emergency shelters, 17% of those offered priority access to a long-term housing subsidy experienced a measure of recent housing instability around the three-year follow-up, compared with 38% of those assigned to usual care. That measure included homelessness, doubling up, or an emergency shelter stay. The study examined families in shelters. For an encampment response, use local follow-up to measure durable housing placements and returns to homelessness. [HUD, *Family Options Study: 3-Year Impacts*][hud] · [U.S. Interagency Council on Homelessness, guidance on encampments][usich]

## What leadership has to own

**An honest investigation can lead straight to decisions leaders made about staffing, priorities, permissions, or budgets. That is where the work gets uncomfortable, because the people asking the questions may also be the people who need to change a decision.**

**At the next review, ask who owns the change, what would count as improvement, and when you will know. Then come back on that date and look at what happened.**

## References

- Health and Safety Executive (2004). [*Investigating accidents and incidents*, HSG245][hse].
- Occupational Safety and Health Administration. [*Incident Investigation*][osha].
- National Patient Safety Foundation (2015), hosted by the Institute for Healthcare Improvement. [*RCA²: Improving Root Cause Analyses and Actions to Prevent Harm*][ihi].
- World Health Organization. [*Mental health at work*][who].
- National Research Council (2014). [*The Growth of Incarceration in the United States*, chapter 13][nrc].
- Sara B. Heller (2014). [*Summer jobs reduce violence among disadvantaged youth*, Science][heller].
- Daniel Gubits and colleagues (2016), U.S. Department of Housing and Urban Development. [*Family Options Study: 3-Year Impacts of Housing and Services Interventions for Homeless Families*][hud].
- U.S. Interagency Council on Homelessness (2024). [*19 Strategies for Communities to Address Encampments Humanely and Effectively*][usich].

[hse]: https://www.hse.gov.uk/pubns/books/hsg245.htm
[osha]: https://www.osha.gov/incident-investigation
[ihi]: https://www.ihi.org/library/tools/rca2-improving-root-cause-analyses-and-actions-prevent-harm
[who]: https://www.who.int/news-room/fact-sheets/detail/mental-health-at-work
[nrc]: https://www.nationalacademies.org/read/18613/chapter/15
[heller]: https://www.phila.gov/bestpractices/PDF/Science-2014-Heller-1219-23.pdf
[hud]: https://www.huduser.gov/portal/sites/default/files/pdf/family-options-study-full-report.pdf
[usich]: https://www.usich.gov/guidance-reports-data/federal-guidance-resources/19-strategies-communities-address-encampments

<!--
Revision record
Version: 1.0.0
Created: 2026-11-27 (America/Chicago)
Last revised: 2026-11-27 (America/Chicago)
Sources checked: 2026-11-27 (America/Chicago)
History: 1.0.0 (2026-11-27), first researched rewrite of the supplied essay.

Prompt to recreate this document from scratch

Write a standalone Markdown essay titled “When Root Cause Analysis Stops at Blame” for managers, technical teams, and general readers. Use roughly 1,000 to 1,300 words before references. Open with the tendency to investigate machine failures rigorously and end inquiry once a person can be blamed. Preserve the urgency and moral clarity of an opinion essay while using precise, evidence-based language.

Research HSE’s HSG245 workbook, OSHA’s Incident Investigation guidance, and the Institute for Healthcare Improvement’s RCA² guidance. Explain symptoms, triggers, interacting conditions, and safeguards. Show readers how to define a problem, reconstruct it with affected people, test competing explanations, choose corrective actions, and verify results with an owner and review date. Explain that diagrams and repeated why questions generate leads that require evidence. Acknowledge individual accountability and leadership responsibility.

Use five examples in this order. Invent clearly hypothetical examples of turnover after a staffing cut, missed deadlines after managers assign conflicting priorities, and an outage after a command intended for test runs in production. For each, describe what to check, a plausible intervention, and how to evaluate it. Use WHO’s Mental health at work guidance for the workplace examples. Then distinguish the drivers of incarceration from violence prevention using the National Research Council’s 2014 incarceration report and Sara B. Heller’s 2014 randomized Chicago summer jobs study. State the arrest outcome with its timeframe and study population. Finish the examples with an encampment clearance and distinguish a cleared location from durable housing outcomes. Use HUD’s 2016 Family Options Study for the randomized evidence on priority offers of housing subsidies to families recruited from shelters, and USICH’s 2024 encampment guidance for policy context. Verify the comparison, population, follow-up, and outcome definition for any statistic. Keep policy inferences within the scope of the evidence.

Close by asking what change leadership owns and when results will be reviewed. Place descriptive source links near the relevant claims and include a short reference list. Write an original essay in UTF-8 Markdown. End the file with one HTML comment recording the version, creation and revision dates, source-check date, revision history, and this recreation prompt. Use the actual dates for the recreated file.
-->



##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

Great men are not born great, they grow great. <br/>
**- Don Vito Corleone** <br/>

##

I helped a man climb a mountain and found that I too had reached the top. <br/>
**- Bob Proctor** <br/>

##

Knowledge and ego are directly related. The less knowledge, the greater ego. <br/>
**- Albert Einstein** <br/>

##

Because I am nothing, I can image myself to be anything. <br/>
If I were somebody, I wouldn't be able to. <br/>
**- Fernando Pessoa** <br/>

##

The saddest aspect of life right now is that science gathers
knowledge faster than society gathers wisdom. <br/>
**- Isaac Asimov** <br/>

##

**Building Wealth** <br/>
[Tom - Lazy Investor](https://www.youtube.com/@1MillionWithin5Years)


##