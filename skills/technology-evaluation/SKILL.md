---
name: technology-evaluation
description: Write or review a Technology Evaluation, the document that compares candidate technologies, products, libraries, or platforms against agreed criteria and recommends one. Covers the decision to be made, constraints, weighted criteria with scoring anchors, long-list screening, evidence for each short-listed option, proof-of-concept and benchmark results, the scoring matrix, sensitivity analysis, cost of ownership, lock-in and exit cost, the recommendation and its risks, and the decision record. Use when asked for a "technology evaluation", "tech evaluation", "trade study", "trade-off analysis", "options analysis", "vendor comparison", "tool selection", "build vs. buy", or "which X should we use", or when asked to add/fill in one of those sections. Not for the design of the system built with the chosen technology, which is the design-document skill, or the stakeholder-facing write-up, which is the solution-document skill.
---

# Technology Evaluation

A Technology Evaluation answers **which of these should we use, and why**. Its readers are the engineers and tech leads who will live with the choice, and the person or group who makes it. They know the domain. They may know one or two of the candidates well and the rest not at all, and they will look for bias toward the one the author already uses.

Its job is a choice that holds up later. If a reader can't see why the winner won, or can't tell whether a small change in priorities would have picked a different option, the evaluation has failed.

## What belongs here

The decision, the criteria and why they matter, each option's evidence against those criteria, the comparison, and the recommendation. Enough about each option to judge its fit, and no more.

Not the design of the system built with the winner. That goes in the design document, written with the `design-document` skill, whose Alternatives section links here instead of repeating the comparison. Not the business case for a non-technical reader either. That goes in a solution document, written with the `solution-document` skill.

## Before writing

Gather these, in order:

1. **The decision.** What is being chosen, at what level (a protocol library, a message broker, a hosting platform), and what is already fixed. A choice framed too broadly can't be scored. A choice framed too narrowly has already been made.
2. **The decider and the deadline.** One named person or group, and the date by which the choice is needed, with what slips if it's late.
3. **The existing system.** Read the code, configuration, and infrastructure the choice must fit. Integration cost is often the deciding criterion, and it comes from the existing system, not the candidates.
4. **Constraints.** Pass/fail requirements: platforms, licenses, standards, vendor policy, security certifications, support lifetime.
5. **Criteria and weights**, agreed with the decider **before** any option is scored. Record who agreed and when.
6. **The long list.** Every option a reviewer might ask about, including keeping what exists today and, where realistic, building it.

Don't invent a fact about a product. Vendor documentation, pricing, and support terms change, and a reader can't tell a guess from a checked fact. Mark it in place as `**TBD:** <the question that settles it> (Owner: <name or role>)`.

## Structure

Copy `template.md` and fill it in. The template gives the headings, their order, and the fields each section needs. Keep every heading. If a section doesn't apply, say so in one line, such as `*Not applicable. No proof of concept was run; see Open questions.*`

The guidance below covers what the template can't show.

### Summary

One paragraph: the decision, the recommended option, the main reason, the margin over the runner-up, and the biggest risk. Many readers read only this and the Recommendation. If the result is close, say so here.

### Context

- **Decision needed.** One sentence a reader can answer by naming an option.
- **Current state.** What is used today, what's wrong with it, and what forces the decision now: end of support, a new requirement, an incident, or a cost change.
- **Scope.** The out-of-scope list matters more. Name related choices this evaluation doesn't make, such as the hosting platform when choosing a database.

### Requirements

- **Constraints.** Pass/fail only. An option that fails one is out, however well it scores elsewhere. If a "constraint" could be traded against something else, it's a criterion. Keep the list short, because every constraint removes options without comparison.
- **Criteria.** Five to eight is usually right. More than ten dilutes the weights until nothing decides. Each criterion measures one thing. "Performance and scalability" is two criteria.
- **Weights.** Weights add up to 100. Give the reason for each heavy weight. A criterion that every option meets equally doesn't distinguish them, so drop it or note that it was checked.
- **Scoring anchors.** For each criterion, describe what earns a 1, a 3, and a 5, in terms someone else could check. "5: sustains 10,000 tags/sec on the reference hardware" is an anchor. "5: excellent performance" isn't. Without anchors, two reviewers score the same evidence differently.

Criteria often worth considering: functional fit, integration with the existing stack, performance, operability, security, platform support, license and cost, support lifetime and vendor health, community and documentation, team skills, and exit cost. Choose the ones that separate these options for this decision.

### Options

- **Long-list screening.** One row per option considered, with the constraint it failed or the reason it wasn't short-listed. This answers "did you look at X?" before anyone asks.
- **Short-listed options.** Three or four, including the status quo. For each, give the exact product and version evaluated, how it would fit the existing system, and the evidence for each criterion.
- **Evidence.** Each piece of evidence says where it came from: measured in a proof of concept, documented by the vendor, reported by a reference customer, or assumed. Weigh vendor claims for what they are. Date anything that changes, such as prices, versions, and support end dates.
- **Strengths and weaknesses.** Every short-listed option has both. An option with no weaknesses wasn't examined.

### Evaluation

- **Proof of concept and benchmarks.** What was tested, on what hardware and data, the results, and what wasn't tested. A benchmark on the vendor's demo data says little about your load. Give results as numbers with the conditions that produced them.
- **Scoring matrix.** Raw scores and weighted totals, with each score traceable to the evidence. Round totals to whole numbers. Decimals suggest more precision than 1-to-5 scores give.
- **Sensitivity analysis.** Check whether the winner changes when any single weight moves by 10 points, or when a disputed score changes by one. If it does, say which change flips the result. If the top two are within about 10% of each other, the matrix doesn't decide. Name the tiebreaker and use it openly.
- **Cost of ownership.** Over a stated period, usually three to five years: licenses, support, hosting, migration, training, and staff effort. Include exit cost, which is what it takes to move off the option later. It's the cost most often left out.

### Recommendation

- One option, or a conditional recommendation that names the condition. "Option B, if the vendor confirms Linux ARM support by March; otherwise Option A."
- The reason in two or three sentences, tied to the heaviest criteria.
- The runner-up, and what would make it the better choice.
- Risks of the recommended option, each with a mitigation and an owner.
- **Revisit triggers.** The events that should reopen the decision, such as a license change, the vendor being acquired, or load passing a named threshold.

### Open questions

Each one has an owner and says whether it blocks the decision. If its answer would change a score, say which one.

### Decision

Left blank in review. When the decider acts, record the option chosen, the date, who decided, the reason, and any conditions. If the decision differs from the recommendation, record why. That's information a later reader needs, not a failure of the evaluation.

### Appendix

- **References.** Vendor documentation, benchmark reports, and earlier evaluations, each with the version or date it describes.
- **Glossary.** Terms an engineer outside this project wouldn't know, including product-specific terms that differ between vendors for the same idea.

## Writing standard

Use the `doc-style` skill, then run `unslop` over the finished draft, tables and diagram labels included. Don't let the pass remove numbers, sources, dates, `TBD` markers, owners, or weaknesses. Also:

- **Neutral until the Recommendation.** Describe every option in the same voice and depth, with the same table for each. Hold the author's preference until the Recommendation section.
- **Exact names and versions.** "PostgreSQL 16.4 with TimescaleDB 2.15", not "Postgres". Use the vendor's spelling.
- **Numbers, not adjectives.** "p95 write latency of 12 ms at 5,000 tags/sec", not "fast".
- **No marketing language**, including language copied from vendor pages. "Enterprise-grade" and "seamless" score nothing.
- **Dated facts.** State the date for prices, support policies, and release status. An evaluation is read months later, when these have changed.
- **A reason for every weight and every score**, next to the number.

## Reviewing an existing technology evaluation

Check each section against the guidance above, then:

1. Can a reader state the decision in one sentence, and who makes it?
2. Were the criteria and weights fixed before scoring, and does each heavy weight have a reason?
3. Does every score trace to evidence with a source, and are the anchors specific enough that someone else would give the same score?
4. Are the options described with equal depth and fairness, including the status quo?
5. Does the sensitivity analysis show whether the result is robust, and does the summary say so if it's close?
6. Does the cost of ownership include migration and exit cost?
7. Are prices, versions, and support dates dated?
8. Does the recommendation name the runner-up, the risks, and the revisit triggers?
9. Have the `doc-style` and `unslop` passes been done?
