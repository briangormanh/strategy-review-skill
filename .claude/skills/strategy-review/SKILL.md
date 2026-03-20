---
name: strategy-review
description: Review quarterly SEO strategy documents for hour totals, hour reasonableness per task, strategy structure and balance (admin overhead, content cadence, link building consistency), client name consistency, task detail sufficiency, quarterly report placement, writing quality, and strategic alignment. Requires a .docx strategy file and optionally a client context folder.
argument-hint: /path/to/strategy.docx [hours_per_month] [/path/to/client/folder]
---

# Quarterly Strategy Review

Review a quarterly SEO strategy document against Sixth City Marketing standards. Runs in ONE PASS — no intermediate approvals.

## Inputs

The user provides:

1. **Strategy document** (required) — path to a `.docx` file
2. **Hours per month** (required) — the client's monthly hour allocation (e.g., 10, 14, 19, 20). If not provided, ask before proceeding. Typical amounts: 8, 10, 14 (most common), 19, 20 (some clients have more or fewer).
3. **Client context folder** (optional) — path to a client folder containing business snapshot, past strategies, call transcripts, Work Zone exports, etc. Enables the strategic alignment check.

## Quarter-to-Month Mapping

- **Q1:** January, February, March
- **Q2:** April, May, June
- **Q3:** July, August, September
- **Q4:** October, November, December

The first month of each quarter is the **quarterly report month** (January, April, July, October).
The last month of each quarter is the **next-quarter strategy month**.

---

## Execution Flow

### Step 1: Convert and Parse the Document

```bash
textutil -convert txt -stdout "/path/to/strategy.docx"
```

Read the full text output. Extract:

- **Header client name** — the client name from the document title/header (first line or two)
- **Document date**
- **Quarter and year** — infer from the months present
- **Monthly sections** — identify each month's tasks
- **Per-task data:** task title, hours (look for patterns like "(3 hours)", "(30 mins)", "(1 hour)", "(.5 hours)", "(1.5 hours)"), task description, any URLs mentioned

### Step 2: Read Client Context (if folder provided)

If a client context folder was provided, scan it and read available context:

```bash
ls -laR "<folder_path>"
```

Look for and read:
- **Client context file** — `.md` file named "context", "client-context", "notes", "client-notes", or similar (e.g., `context.md`, `client-context.md`). This is a curated summary created during prior exploration of the client's folder and site data. If found, read it first — it provides a consolidated view of the client's business, site issues, priorities, and strategic history that informs all other checks. Treat it as the primary context source and supplement with the files below.
- **Business snapshot / onboarding doc** — file named "snapshot", "onboarding", "info", "business", "website info", or similar
- **Past strategy documents** — `.docx` files with "strategy" in the name
- **Call transcripts** — `.txt`, `.docx`, or `.pdf` files with "call", "transcript", "meeting", or "notes" in the name
- **Work Zone exports** — files with "work zone", "workzone", "tasks", or "planned" in the name
- **Content plans** — files with "content plan", "content calendar" in the name

Extract key context:
- Client's stated priorities and goals
- Services/products offered
- Target audience
- Website URL / domain
- Past quarter's focus areas
- Any planned or completed tasks from Work Zone

### Step 3: Run All Checks

Execute these checks against the parsed document:

---

#### Check 1: Hour Totals

For each month in the document:

1. Parse every task and extract its hour value. Convert all to decimal hours:
   - "3 hours" → 3.0
   - "30 mins" → 0.5
   - "1.5 hours" → 1.5
   - ".5 hours" → 0.5
   - "1 hour" → 1.0
2. Sum all task hours for the month
3. Compare against the stated hours per month

**Present a clear table:**

| Month | Tasks | Total Hours | Budget | Difference |
|-------|-------|-------------|--------|------------|

**Flagging logic — under budget (buffer awareness):**

Strategists often intentionally allocate fewer hours than the monthly budget to leave buffer room for tasks that run over during execution. Being under budget in the strategy is not the same as leaving hours unused — it's accounting for execution variance. Use tiered flagging:

- **≤1 hour under per month:** Standard buffer practice. Note it in the table but do **not** flag it as a problem. Frame as: "Within normal buffer range."
- **1–2 hours under per month:** Acknowledge as likely intentional buffer, but note the opportunity cost. Frame as: "If the buffer isn't needed, there may be room for a small additional task — worth confirming this is intentional."
- **2+ hours under per month:** Flag. This is more slack than typical buffer accounts for. Frame as: "This exceeds typical buffer — consider whether an additional task could absorb the difference."

**Flagging logic — over budget:** Always flag months that exceed the budget. Frame as: "Over budget by X hours — confirm which task should flex or whether additional hours are approved."

**Quarterly total:** Show quarterly total vs. expected (hours_per_month × number_of_months in the doc). Calculate the average monthly buffer (total difference ÷ number of months). If the average buffer is ≤1 hour/month, frame as standard practice. If >1 hour/month, note it as worth reviewing.

**Note:** Some strategy docs cover a partial first month (e.g., "December" before Q1 starts). Count these months separately and note them as partial/onboarding months where exact hour matching may not apply.

**8 HPM clients — special rules:**

- **Month 1 bonus hours:** 8 HPM clients typically receive +2 to +4 extra hours in their first month for setup tasks (kick-off meeting, strategy creation, keyword bank, tracking setup, etc.). When reviewing month 1 of a new 8 HPM client, use 10–12 hours as the budget rather than 8.
- **Hours not displayed to client:** 8 HPM strategies omit hour allocations in the client-facing document. The review should still verify that internal hours add up correctly, but flag if hours are still visible in a doc intended for the client. Note: "8 HPM strategies should not display hours — confirm these have been removed before sending to the client."

---

#### Check 2: Client Name Consistency

Compare the **header client name** against:

1. **URLs in tasks** — extract all URLs and check that the domains align with the header client name. Flag if the header says one client but URLs point to a different client's domain.
2. **Client name references in task descriptions** — look for any client name mentions in the body text. Flag inconsistencies.
3. **Email addresses** — check any email addresses mentioned for domain alignment.

This catches the common error of copy-pasting a strategy from one client and forgetting to update the header (or vice versa).

---

#### Check 3: Writing Quality

Review the full document for:

- **Grammar and spelling errors** — flag specific instances with the incorrect text and correction
- **Clarity issues** — vague descriptions, unclear sentences, ambiguous instructions
- **Consistency** — check that similar tasks use consistent language (e.g., don't say "optimize" in one place and "optimization" as a task title in another for no reason; don't alternate between "we will" and "we'll" erratically)
- **Professional tone** — flag anything too casual or too jargon-heavy for a client-facing document

Keep this section focused — don't nitpick. Flag the things that would make the document look unprofessional or cause confusion.

---

#### Check 4: Task Detail Sufficiency

This is critical. For each task that involves **writing new content** or **optimizing an existing page**, check that the description includes enough information for a copywriter to execute the work independently. The strategy document feeds into Work Zone, where a copywriter will pick up the task without additional context from the strategist.

**For page optimizations, check for:**
- [ ] Target URL (specific page being optimized)
- [ ] What will be done (meta data, headers, content additions, etc.)
- [ ] Word count target or range
- [ ] Key sections or content points to include (especially for significant content additions)
- [ ] Competitive advantages or differentiators to emphasize (when relevant)
- [ ] Reference pages or competitors to look at (when available)

**For new page creation (blog posts, landing pages, service pages), check for:**
- [ ] Page topic and purpose
- [ ] Word count target
- [ ] Key sections or content structure to follow
- [ ] Reference pages or competitors
- [ ] Any client-specific information to incorporate
- [ ] Where the page will live / how it connects to the site (navigation placement, internal linking)

**Note:** Keywords are intentionally omitted from these checklists. The team is moving toward natural writing — copywriters should not receive keyword lists.

**TBD is acceptable but must be called out.** When the strategist explicitly flags something as TBD — e.g., "Once we receive more info from the client..." or "TBD pending client response" — this is fine at strategy-writing time. However, TBDs are a ticking clock: if they aren't filled in before the task reaches Work Zone, the person assigned (copywriter, dev, etc.) won't know what to do. Mark every TBD task with 📋 so the reviewer can easily spot them and remind the strategist to circle back before handoff.

**Rate each content task:** Excellent / Sufficient detail / Needs more detail / 📋 TBD (needs detail before Work Zone)

For tasks rated "Needs more detail," provide specific suggestions for what's missing and what should be added. Frame suggestions as helpful additions, not criticisms.

**What "Excellent" looks like — real examples from reviewed strategies:**

The bar for "Excellent" is: a copywriter (or dev, or designer) can execute the task without a follow-up conversation with the strategist. These patterns have been validated across multiple strategy reviews:

1. **New page with competitive context** — Names specific competitors, explains the positioning angle, includes section structure, nav placement, URL, word count, and search volume data when available. Example: a TMS page task that named Truckstop, Loadsmart, and Alvys as competitors, outlined a "full TMS vs. telematics-only" positioning angle, included a "Who It's For" section breakdown, and cited 3,100+ monthly searches for the target term.

2. **Blog post with content outline** — Goes beyond topic + tie-back URL to include specific sections to cover, an internal linking plan (which existing pages to link to/from), word count target, and reference pages. Example: a legal blog post that outlined sections, named the existing pillar pages it should link into, and gave a 500+ word count target.

3. **Internal linking task with clear scope** — Explains *why* it matters (e.g., "blog posts are under-linked, service pages only carry nav equity"), *what* to do (e.g., "add 3+ meaningful inlinks to listed pages"), *where* the targets are (links to a tracking doc or lists the URLs), and a quality standard (e.g., "links should be placed where they genuinely help the reader").

4. **Page optimization with before/after clarity** — Names the target URL, specifies what's changing (meta data, headers, content sections), provides the new content direction or section structure, and explains why the change matters (e.g., "current page ranks position 8–12 for X — adding Y section addresses the gap").

When a task hits "Excellent," call it out — this is the standard the team should aim for. When a task is "Sufficient," note what one or two additions would elevate it to "Excellent." This creates a natural improvement path without being punitive about tasks that are already workable.

**4b. Blog Post ICP Alignment (funnel content mindset)**

For every blog post task in the strategy, evaluate whether the topic is mapped to the client's actual buyer — not just "has search volume" or "relates to the industry."

Read the funnel content mindset reference bundled alongside this skill at `.claude/skills/strategy-review/funnel-content-mindset.md` (relative to the project root).

**The core test:** Would the client's actual ICP (ideal customer profile) search for this topic? Not "does it have volume" and not "does it relate to their industry" — but does it match how their specific buyer thinks and searches?

**What to look for in each blog post task:**

1. **Generic TOFU red flags** — Topics like "What is [basic concept]" or "X Tips for [broad topic]" that would attract students, interns, or casual browsers rather than the client's buyer. Example: "What is email marketing" for a client selling enterprise marketing automation.

2. **ICP-mapped TOFU (good)** — Discovery-level content that's anchored to the buyer's role, challenges, or decision context. Example: "How CMOs measure marketing efficiency in a down market" for the same enterprise client.

3. **Generic BOFU red flags** — "Best [product category]" listicles that don't match how the client's buyer actually evaluates options. Example: "Best email marketing software" when selling to Fortune 500 procurement teams.

4. **ICP-mapped BOFU (good)** — Purchase-stage content filtered through the buyer's specific requirements. Example: "Marketing automation platforms with SOC 2 compliance and Salesforce integration."

**How to evaluate when you don't have deep client context:**

If a client context folder was provided (or a context.md exists), use the business snapshot, ICP info, and past strategies to assess alignment. If no client context is available, evaluate based on what you can infer from the strategy itself — the client name, URLs, industry, and task descriptions. Flag topics that look generically templated rather than buyer-specific, even without full ICP info.

**Rating (add to each blog post task alongside the detail rating):**

- ✅ **ICP-aligned** — Topic clearly maps to the client's buyer persona and their stage in the journey
- ⚠️ **Generic / unclear mapping** — Topic has potential but reads like it could be for anyone in the industry, not specifically the client's buyer. Suggest how to sharpen it.
- ❌ **Wrong audience** — Topic would attract people who will never become the client's customer

**Output:** Add the ICP alignment rating to each blog post task in the Task Detail Review section, right after the detail level rating. When flagging ⚠️ or ❌, include a brief note on who the topic *would* attract vs. who the client's buyer actually is, and suggest a reframe if possible.

**Framing:** This is about making every blog post earn its place. The strategist's time is limited — a blog post that attracts the wrong audience is a wasted deliverable. Frame suggestions as "this could be sharper" not "this is wrong."

---

#### Check 5: Quarterly Report and Strategy Task Placement

Check for proper placement of recurring structural tasks:

1. **Quarterly Report task** — applies only to clients with **>10 HPM**. Should appear in the **first month** of the quarter (January for Q1, April for Q2, July for Q3, October for Q4). This is done by the Account Manager. Flag if missing.
   - Note: hour allocation for the quarterly report varies by client's total monthly hours. Typical: 1 hour.
   - **≤10 HPM clients do not get a quarterly report.** These clients don't have the budget for it. Flag if a quarterly report task appears in a ≤10 HPM strategy.

2. **Next-Quarter Strategy task** — should appear in the **last month** of the quarter (March for Q1, June for Q2, September for Q3, December for Q4). Flag if missing.
   - Typical: 3 hours.

3. **Strategist Account Review** — tiered rules per AM director guidance (the strategy month is the last month of the quarter):

   | Client Budget | Months 1 & 2 | Month 3 (Strategy Month) |
   |---|---|---|
   | ≤10 HPM | No review task | No review task |
   | 14 HPM | 1 hour | 30 minutes |
   | >14 HPM | 1–1.5 hours | 1–1.5 hours |

   **Flagging logic:**
   - **≤10 HPM:** Flag if a strategist review task appears in *any* month. These clients are deliverable-based only — there's no room for a catch-all review task.
   - **14 HPM:** Flag if month 3 review exceeds 30 minutes, or if months 1–2 exceed 1 hour.
   - **>14 HPM:** Flag if any month exceeds 1.5 hours.

   **When flagging, suggest alternatives the strategist can use instead of inflating the review task:**
   - Log meeting prep time to the monthly meeting/account management task — this gives wiggle room to dig into something before the client call.
   - If they need more research time than allocated, they can request a dedicated task from the AM rather than padding the review.
   - If there's a common theme they're researching across multiple clients, suggest logging it as a training task instead — the AM team has bandwidth for that.

   **Framing:** The goal is protecting deliverable time. Between strategy, account review, meetings, and the quarterly report, lower-budget clients can end up with only 5–6 hours of actual work — which clients will notice. The review task is useful, but it needs to stay proportional.

4. **Account Management task** — should appear in every month. Flag if missing from any month.

5. **AI Search mention** — the strategy should contain at least *some* reference to AI search. This is an agency-wide initiative — clients are increasingly aware of AI search (ChatGPT, Gemini, AI Overviews, etc.) and some are worried their strategies don't account for it.

   **What counts:** Any mention is sufficient — a dedicated task, a heading like "SEO / AI Search," a note within a task description about AI visibility, a reference to AI Overviews monitoring, etc. The bar is low: just *something* that shows the strategist is thinking about it.

   **What to search for:** Scan the full document text for terms like "AI search," "AI visibility," "AI overview," "AI overviews," "AIO," "ChatGPT," "Gemini," "generative search," "SGE," "LLM," or "artificial intelligence" (case-insensitive).

   **If nothing is found:** Flag it with a note like: "No mention of AI search found in this strategy. Consider adding a note, heading, or task reference — even brief — to show clients that AI search visibility is on our radar. This is an agency priority and clients are increasingly asking about it."

   **If found:** Note it as a pass and briefly mention where it appeared (e.g., "AI search referenced in January under 'SEO / AI Search Optimization' task").

6. **Excluded tasks (8 HPM only)** — 8 HPM clients do not have budget for certain tasks. Flag if any of these appear:
   - **CallRail / HubSpot** — not included at this tier. Flag if present.
   - **GTM setup / Microsoft Clarity** — not included initially, but could be added in later quarters. Flag if present in the first strategy for a new 8 HPM client; acceptable in subsequent quarters if the strategist explicitly notes it.
   - **SEO plugin tasks** — not part of the 8 HPM scope. If the strategist identifies an SEO plugin opportunity, it should be framed as a recommendation to the client's web team, not as a billable task.

   **Framing when flagging:** "This task isn't typically included at the 8 HPM tier — consider removing it or suggesting it to the client's web team as an opportunity."

---

#### Check 6: Hour Reasonableness per Task

Compare each task's hour allocation against the benchmarks below, derived from 34 Q1 2026 strategies (731 task allocations). Flag any task that falls **outside the typical range** — this is advisory, not a hard fail. The strategist may have a good reason (complex client, large budget, etc.), so frame flags as "worth a second look."

**Benchmarks:**

| Task Type | Typical Range | Notes |
|---|---|---|
| Account Management | 2–3 hrs | 4h acceptable for high-touch accounts |
| Strategist Account Review | 0.5–1.5 hrs | Tiered by budget — see Check 5 for details |
| Quarterly Report | 1 hr | Nearly zero variation across 30 instances |
| Next Quarter Strategy | 2–4 hrs | 5h only for large/new clients |
| Blog Post | 3 hrs | 4–5h for long-form or research-heavy pieces |
| Page Optimization | 1–3 hrs | 4–5h only for complex consolidations |
| New Page Creation | 2–3 hrs | 2h for short landing pages, 3h for service pages |
| Link Building (PR/HARO) | 1–2 hrs | |
| Link Building (Directory/Local) | 2–3 hrs | |
| Internal Linking | 1–2 hrs | |
| Graphics/Visual Content | 1–2 hrs | |
| Web Dev/Design | 1–2 hrs | |
| Google Business Profile | 1–2 hrs | |
| Social Media | 1–2 hrs | |

**How to match tasks to benchmarks:**
- Normalize the task title: strip month names, client names, and extra detail to find the core task type
- A task like "Write Blog Post – Best Dumpster Rental Practices" maps to **Blog Post**
- A task like "Optimize Service Page – Residential Dumpster Rental" maps to **Page Optimization**
- A task like "Create New Landing Page – Cleveland Dumpster Rental" maps to **New Page Creation**
- If a task doesn't clearly match any benchmark, skip it — only flag tasks with a clear category match

**Output format:**

For each flagged task, show:
- Task name and month
- Allocated hours vs. typical range
- A brief, tactful note (e.g., "Blog post allocated 1 hour — typical is 3 hours. Worth confirming this is intentional.")

If all tasks fall within expected ranges, print: "All task allocations fall within typical ranges."

---

#### Check 7: Strategy Structure & Balance

These structural checks catch imbalances in how hours are distributed across the quarter. All are advisory — flag for review, not hard fails. Derived from 34 Q1 2026 strategies (102 client-months).

**7a. Admin Overhead Percentage**

Calculate admin overhead: sum all Account Management + Strategist Account Review + Quarterly Report (if applicable — only >10 HPM clients) + Next-Quarter Strategy hours for the quarter. Divide by total quarterly hours.

- **Expected:** under 50%
- **Context:** Small-budget clients (10h/month) will naturally run 40–45%. Anything over 50% means the client is paying more for admin than actual SEO work. Flag with the actual percentage and a note like "Admin tasks consume X% of this client's quarterly hours — consider whether any admin allocations can be trimmed to free up work hours."
- **Benchmark by budget tier:**
  - Micro (8h/mo): ~50% admin is typical — this is expected and unavoidable at this tier. Do not flag unless it exceeds 55%.
  - Small (9–10h/mo): ~43% admin is typical
  - Medium (11–16h/mo): ~36% admin is typical
  - Large (>16h/mo): ~26% admin is typical

**7b. Tasks per Month**

Count the number of individual task line items per month.

- **Expected range:** 5–9 tasks per month
- **8 HPM exception:** Expected range is 3–6 tasks per month. These clients have very lean strategies by design — fewer tasks is normal, not a problem.
- **Flag:** Fewer than 4 (may indicate tasks are bundled too broadly for Work Zone) or more than 12 (may indicate over-splitting). For 8 HPM, flag fewer than 3 or more than 8.

**7c. Content Every Month**

Check that every month has at least one content task — defined as a blog post, page optimization, or new page creation.

- **Expected:** At least 1 content task per month
- **Flag:** Any month with zero content work. This pattern did not exist across 102 client-months in the benchmark data. Note: "content updates" or misc edits count if they involve substantive writing, but quick meta-data-only changes do not.

**7d. Link Building Cadence**

If the strategy includes link building in any month, check whether it appears in all months of the quarter.

- **Expected:** If present, link building should run every month (71% of link-building clients do this)
- **Flag:** Link building appearing in only 1 or 2 months. Note: "Worth confirming — link building typically runs every month when included in the strategy. Is the gap intentional?"
- **Skip this check** if the client has no link building tasks at all (18% of clients don't).

**7e. Content Share of Non-Admin Hours**

Calculate what percentage of non-admin hours goes to content creation (blog posts + new pages + page optimizations).

- **Expected range:** 50–70% of non-admin hours
- **Flag:** Below 30% (client may not be getting enough content work) or above 95% (no diversification into link building, technical work, etc.). Frame as an observation, not a problem — some clients genuinely need an all-content quarter.

**7f. Link Building Tactic Review**

For every link building task in the strategy, cross-reference against the link building tactics summary bundled alongside this skill at `.claude/skills/strategy-review/link-building-reference-summary.md` (relative to the project root). This condensed file contains every tactic with its business type, priority, timing/phase, and goal in a single table.

**Step 1: Determine the client's business type.** Based on the strategy document, client context (if available), and URLs — classify the client as local, ecommerce, national/B2B, SaaS, or a combination. This determines which tactics from the reference are relevant.

**Step 2: Evaluate each link building task.** For each link building task in the strategy:

1. **Match to reference** — Does the tactic appear in the reference? If so, is the hour allocation and description consistent with the reference's guidance on priority, timing, and frequency?
2. **Business type fit** — Is this tactic appropriate for this client's business type? A local client doing "Software Directory Submissions" or a SaaS client doing "Local Chamber of Commerce" would be a mismatch.
3. **Phase appropriateness** — The reference defines 3 phases (Foundation → Research → Active Outreach). For newer clients (first 1-2 quarters), foundation and research tactics should dominate. For established clients, outreach and content-based link building should be in play. Flag if the phase doesn't match the client's maturity.

**Step 3: Check for missed opportunities.** Based on the client's business type, scan the reference for high-priority tactics that are absent from the strategy. Only flag tactics tagged as **High priority** for the client's business type — don't overwhelm with every possible tactic.

**Output format:**

```
### Link Building Tactic Review

**Client type:** [Local / Ecommerce / National-B2B / SaaS / Hybrid]

**Tactics in strategy:**
- [✅/⚠️] [Tactic name] — [Month] — [assessment]

**Missed high-priority tactics:**
- [Tactic name] — [why it's relevant for this client type, per reference]

**Overall:** [✅ Tactics are well-matched / ⚠️ Some gaps worth considering / ❌ Significant mismatch with client type]
```

**Skip this check** if the strategy contains no link building tasks at all. In that case, just note: "No link building tasks in this strategy — skipping tactic review. See Check 7d for cadence assessment."

**Framing:** The reference is a menu, not a mandate. Not every tactic fits every client. The goal is catching mismatches (wrong tactic for the business type) and surfacing high-value opportunities the strategist may not have considered. Frame missed opportunities as "worth considering" not "should have included."

---

#### Check 8: Strategic Alignment (only if client context folder provided)

Cross-reference the strategy document's tasks against the client context:

1. **Priority alignment** — do the tasks address the client's stated priorities and goals? Are any major priorities not represented in the quarter's work?
2. **Strategic continuity** — see the detailed sub-check below.
3. **URL consistency** — do the URLs in the strategy match the client's actual website domain?
4. **Content plan alignment** — if a content plan exists, do the strategy tasks align with it?
5. **Missed opportunities** — based on the business context, are there obvious opportunities the strategy doesn't address?

This check is advisory — it surfaces observations for the reviewer to consider, not hard pass/fail items.

---

**8.2: Strategic Continuity (past strategy cross-reference)**

This sub-check runs when past strategy documents exist in the client folder. It answers: *Are we building toward something, or just filling hours?*

**Finding and summarizing past strategies:**

Scan the client folder for files with "strategy" in the name (case-insensitive). Look for `.docx`, `.txt`, `.pdf`, and other document formats. Exclude the current strategy being reviewed.

**Important — summarize, don't hold full text.** For each past strategy found, convert/read it, then immediately extract a compact summary and discard the full text from working memory. This prevents past strategies from consuming context that's needed for the analysis.

For each past strategy, extract this summary structure:
```
**[Quarter Year]:**
- Content tasks: [list of blog posts, page optimizations, new pages — topic and target URL only]
- Link building: [tactics used]
- Technical/other: [any non-content, non-link tasks]
- Multi-quarter goals mentioned: [any explicit roadmap items]
```

Process each past strategy one at a time — read, extract summary, move on. Do NOT hold multiple full strategy documents in context simultaneously.

Sort summaries chronologically — oldest first.

**What to look for:**

1. **Priority threads** — Identify recurring themes across quarters. Are there initiatives that span multiple quarters (e.g., building out service area pages, a content hub, a link building campaign)? Does the current strategy continue these threads or quietly drop them?

2. **Pages built on** — If past strategies created new pages or optimized existing ones, does the current strategy build on that work? (e.g., internal linking to new pages, content clusters around new topics, follow-up optimizations based on performance). Flag pages that were created but never referenced again.

3. **Dropped initiatives** — If a past strategy started something (e.g., "Phase 1 of service page buildout," a blog series, a technical audit), does the current strategy continue it? If not, is there an explanation? Dropping work silently is the concern — an explicit pivot is fine.

4. **Escalation and evolution** — Is the work getting more sophisticated over time? Early quarters might focus on foundational pages and basic optimization; later quarters should show progression toward more strategic content, competitive positioning, or new channels.

5. **Repetitive tasks without progression** — Flag tasks that appear identically across multiple quarters with the same description (e.g., "Optimize homepage" every quarter with the same scope). This may indicate a task being used as filler rather than building toward a goal.

**What NOT to flag:**

- Recurring operational tasks (account management, link building, GBP management) — these are expected to repeat.
- Strategies that are the client's first quarter — nothing to compare against.
- A strategic pivot that's clearly intentional (e.g., new product launch, industry shift).

**Output format:**

Present continuity findings under the Strategic Alignment section:

```
### Strategic Continuity
**Past strategies found:** [list with quarter/year, or "None found — skipping continuity check"]

**Priority threads across quarters:**
- [Theme] — [which quarters, current status]
- [Theme] — [which quarters, current status]

**Continuity strengths:**
- [What the current strategy does well in building on past work]

**Continuity gaps:**
- [Dropped or stalled initiatives worth revisiting]
- [Pages created but never built on]

**Progression:**
- [Is the work evolving, or holding steady?]
```

If no past strategies are found in the client folder, print: "No past strategy documents found in the client folder — skipping continuity check. Include past strategies (`.docx`, `.txt`, `.pdf`, etc.) in the folder to enable cross-quarter analysis."

---

### Step 4: Present the Review

Print the review directly to the terminal. Use this structure.

**Status emoji convention — use consistently throughout the review:**
- ✅ = passed / no issues
- ❌ = failed / needs to be fixed
- ⚠️ = advisory / worth a second look (not a hard fail, but something the strategist should consider)
- 📋 = TBD / acceptable now but needs detail filled in before the task reaches Work Zone

```
# Strategy Review: [Client Name] — [Quarter] [Year]
**Document:** [filename]
**Date:** [document date]
**Monthly Hour Budget:** [X] hours/month

---

## Hour Summary

| Month | Total Hours | Budget | Difference | Status |
|-------|-------------|--------|------------|--------|
| [Month 1] | X.X | X | +/-X.X | ✅/⚠️/❌ |
| [Month 2] | X.X | X | +/-X.X | ✅/⚠️/❌ |
| [Month 3] | X.X | X | +/-X.X | ✅/⚠️/❌ |
| **Quarter Total** | **X.X** | **X** | **+/-X.X** | |

Status per month: ✅ within budget or ≤1hr under (standard buffer), ⚠️ 1–2hrs under (likely intentional but notable), ❌ 2+ hrs under or any amount over budget.

Per-month task breakdowns — only expand months that are flagged ⚠️ or ❌. For ✅ months, just show the total.

### ✅ Month 1: [Name] — X.X hours (within budget)

### ⚠️ Month 2: [Name] — X.X hours (1.5 under budget)
- Task name (X hours)
- Task name (X hours)
- ...

[Expand only flagged months so the reviewer can see where the issue is]

---

## ✅/❌ Client Name Consistency

[Use ✅ if all names/URLs/domains align. Use ❌ if any mismatch found — specific mismatches with quotes from the document]

---

## Quarterly Report & Structure

Show each sub-check with its own emoji:
- [✅/❌] **Quarterly Report** — [present in correct month / missing / present but shouldn't be for ≤10 HPM]
- [✅/❌] **Next-Quarter Strategy** — [present in correct month / missing]
- [✅/⚠️/❌] **Strategist Account Review** — [within tier guidelines / over-allocated / present when shouldn't be]
- [✅/❌] **Account Management** — [present every month / missing from X month]
- [✅/❌] **AI Search mention** — [found where / not found]
- [✅/❌] **Excluded tasks (8 HPM)** — [none found / flagged tasks] *(only show for 8 HPM clients)*

---

## ✅/⚠️ Hour Reasonableness

Use ✅ if all tasks fall within typical ranges. Use ⚠️ for each task outside its range (these are advisory, not hard fails). List each flagged task with its own ⚠️.

---

## Strategy Structure & Balance

- [✅/⚠️/❌] **Admin overhead:** X% of quarterly hours
- [✅/⚠️/❌] **Tasks per month:** [month-by-month count]
- [✅/❌] **Content every month:** [pass or flag months with zero content tasks]
- [✅/⚠️] **Link building cadence:** [pass / not applicable / flag gaps]
- [✅/⚠️] **Content share of non-admin hours:** X%

### Link Building Tactic Review
*(Only if strategy contains link building tasks)*

**Client type:** [Local / Ecommerce / National-B2B / SaaS / Hybrid]
**Tactics in strategy:** ✅ [Tactic], ✅ [Tactic], ⚠️ [Tactic] *(single line, comma-separated — only expand ⚠️ tactics with a brief note)*
**Missed high-priority tactics:** [Tactic] — [one-line reason] *(only list High priority for the client's business type; omit if none)*
**Overall:** [✅/⚠️/❌]

---

## Task Detail Review

**Passing tasks (single line each):**
- ✅ [Task Name] — [Month] — Excellent [+ ✅ ICP-aligned if blog post]
- ✅ [Task Name] — [Month] — Sufficient [+ ✅ ICP-aligned if blog post]

**Tasks needing attention (expanded):**

### 📋 [Task Name] — [Month]
[What's TBD and what the strategist needs to fill in before handoff]

### ❌ [Task Name] — [Month]
[What's missing and specific suggestions for what to add]

### ⚠️ [Task Name] — [Month] *(ICP concern)*
[Who this topic would attract vs. the client's actual buyer, plus a suggested reframe]

Only expand tasks rated 📋, ❌, or ⚠️. Keep ✅ tasks to single lines — no need to generate detail for things that are fine.

If ANY tasks are rated 📋, add a TBD summary box after the individual task reviews:

> **📋 TBD Reminder — X task(s) need detail before Work Zone handoff:**
> - [Task name] — [Month]: [what's TBD]
>
> These are fine for now, but make sure to circle back and fill in the detail before these tasks get assigned.

---

## ✅/⚠️/❌ Writing Quality

Use ✅ if no issues. Use ⚠️ for minor issues (consistency, style). Use ❌ for grammar/spelling errors or anything that would look unprofessional. List each finding with its own emoji.

---

## Strategic Alignment
*(Only if client context was provided)*

Use ✅/⚠️/❌ per observation:
- [✅/⚠️/❌] **Priority alignment** — [observations]
- [✅/⚠️/❌] **Strategic continuity** — [observations]
- [✅/⚠️/❌] **Missed opportunities** — [observations]

---

## Summary

**Results:** ✅ X passed · ⚠️ X advisory · ❌ X to fix · 📋 X TBD tasks pending detail

**Items to address:**
- ❌ [highest priority items first]
- 📋 [TBD tasks that need detail before Work Zone]
- ⚠️ [advisory items after]
```

---

## Important Rules

1. **ONE PASS** — Convert, parse, check, present. Don't ask for approval during execution.
2. **Hours per month is required** — If the user doesn't provide it, ask before starting. Don't guess.
3. **Tactful framing** — The strategist wrote this document. Say "consider adding" not "this is incomplete." Frame suggestions as improvements, not corrections. The strategist is a colleague, not a student.
4. **Be specific** — Quote the exact text when flagging issues. Don't make vague observations.
5. **Task detail check is the highest-value output** — This is what most directly impacts copywriter success. Spend the most attention here.
6. **TBD is fine but must be visible** — "Once we receive info from the client" or explicit "TBD" is acceptable at strategy-writing time. Don't treat it as an error (❌), but always mark it with 📋 and include it in the TBD summary box. The goal is making sure the strategist circles back before the task hits Work Zone.
7. **Partial months** — Strategy docs sometimes include a partial first month (e.g., December before Q1). Note it separately, don't hold it to the same hour standard.
8. **Terminal output only** — Print the review to the terminal. Don't write files unless the user asks.
9. **Context folder is optional** — If not provided, skip the strategic alignment check and note it. The other checks work independently.
10. **Domain detection for client name check** — Extract the domain from URLs in the document and compare against the header client name. The domain is the most reliable signal. E.g., if the header says "Metal Marker Manufacturing" but URLs are `primesoftwaresolutions.com`, that's a clear mismatch.
11. **Drill-down invitation** — After presenting the review, remind the user: "You can ask me to expand on any finding, suggest specific wording improvements, or help adjust the hour allocations."
12. **8 HPM hour display** — 8 HPM strategies should NOT show hour allocations in the client-facing version. If reviewing a doc that still contains hours (e.g., "(3 hours)" next to tasks), flag it: "8 HPM strategies should have hours removed before sending to the client." The internal hour math should still be verified — the strategist needs the hours right even though the client won't see them.
