---
name: "learning-podcast-builder"
description: "Interview the user, then plan and build a private learning podcast series in Gemini Notebook Audio Overviews, optionally tied to a target job (resume vs. job description fit)."
---

# Learning Podcast Builder

Turns a topic into a private, multi-episode learning podcast using Gemini Notebook Audio Overviews: interview → source research → plan doc → optional bridge doc → build in the browser → listen on phone.

It also works as **job prep**: when the learning is tied to a specific role, the series connects the topic to the job description and the user's resume, and opens with a role-fit episode (where the user already fits, partly fits, and has gaps).

**Core rule: interview first, build last.** Do not research sources, write the plan, or open the browser until the interview is done and the user has confirmed the summary.

---

## Phase 1: Interview

Ask in rounds with AskUserQuestion (max 4 questions per round, offer sensible options, the user can always type their own). If AskUserQuestion is unavailable, ask in plain text, 2–3 questions at a time. Skip any question the conversation or memory already answers, and say what you assumed.

### Round 1: Topic and goal
1. **Topic:** What's the subject? How narrow or broad? (e.g., "product management basics" vs. "PM for AI products")
2. **Job alignment:** Is this learning tied to a specific job role? Options: Yes, a specific posting / Yes, a type of role (no posting yet) / No, general learning
3. **Starting level:** New to it / know the basics / experienced, filling gaps / expert, want debate
4. **Personal tie-in:** Should the hosts connect concepts to your own experience? (If yes, a bridge doc is built in Phase 3. If the answer to Q2 is yes, default this to yes.)

If job alignment is "No," also ask **Why** (what you want to be able to do afterward: explain it, apply at work, make a decision, curiosity), then go to Round 2.

### Round 1b: Job-role materials (only if job alignment = yes)
1. **What to connect** (multi-select):
   - Job description (URL or pasted text)
   - Resume (master or a version tailored to this job)
   - Cover letter draft
   - LinkedIn profile or summary
   - Other: role reference doc, screening-keyword notes, company research, interview notes
2. **Where they live:** Already in this Project or memory (check first and list what you found), attached here, or the user will paste them. Reuse an existing resume or bridge doc rather than asking again.
3. **What you want from the job angle** (multi-select): Fit/gap breakdown vs. the posting / learn the role's core skills / interview prep (likely questions and stories) / understand the company and industry
4. **Truth guardrail:** Any titles, numbers, or claims the hosts must not use or overstate? (e.g., "never call me a Product Manager," "don't round up numbers")

Job-mode defaults, unless the user says otherwise:
- **Episode 0 is a role-fit episode** (see the focus prompt below). It's the highest-value episode: the intersection of the role, the resume, and where the user lands against it.
- Later episodes teach the skills the posting emphasizes, each tied back to the posting's language and the user's real stories.
- The job posting is a source in every episode where it adds context.

### Round 2: Podcast type
1. **Format** (maps to Audio Overview formats):
   - Deep Dive: two hosts unpack and connect ideas (default for learning)
   - Brief: bite-sized core ideas
   - Critique: expert review of the material (good for reviewing your own resume or cover letter against a posting)
   - Debate: two hosts argue perspectives (good for contested topics)
   - Mixed: pick per episode
2. **Tone/angle:** Conceptual / practical how-to / case-study driven / skeptical and evidence-first
3. **Anchor material:** Any must-use sources, a book, your own docs? Anything to avoid?

### Round 3: Learning style
1. **How you learn best:** Stories and examples / frameworks and models / compare-and-contrast / questions that make you think
2. **Where you'll listen:** Commute, gym, walking, focused at desk (affects length and whether exercises make sense)
3. **Follow-through:** Short exercise after each episode? A review checklist? Neither?
4. **Interactivity:** Want to use "Join" to ask the hosts questions mid-episode?

### Round 4: Length and depth
1. **Number of episodes** for the pilot (recommend 3, then review before extending)
2. **Episode length:** Short / Default / Long (note Long uses more of the usage limit)
3. **Depth per episode:** One concept per episode (recommended) or survey several
4. **Cadence:** All at once, or a few per day (usage limits reset every 5 hours; roughly two Default Deep Dives fit in one window)

### Clarify before building
After the rounds, write back a short summary (topic, job role if any, materials to connect, goal, level, format, style, length, episode count, personal tie-in yes/no) plus a proposed episode list (titles and one-line focus). Ask: **"Anything to change before I research sources?"** Resolve any conflicts you notice (e.g., "beginner" + "Debate format", 10 Long episodes in one sitting, or a job focus with no posting or resume available) by naming them plainly. Wait for a yes.

---

## Phase 2: Sources

For each episode, find 2–4 sources:
- Prefer primary and reputable sources (original authors, institutes, official docs, peer-reviewed or well-known practitioner sites). Tag each as research-backed or practitioner framework when it matters.
- Verify each URL loads and isn't paywalled (fetch it). Gemini Notebook imports only visible page text and only public YouTube transcripts.
- Keep each notebook narrow: one notebook per episode, few sources, so hosts stay on topic.
- Note any source that may import blank (JS-heavy pages) and a fallback (paste the text). Greenhouse job postings imported cleanly by URL; other job boards may not. If a posting won't import or may be taken down, paste its text.

---

## Phase 3: Write the docs (Markdown)

### Plan doc: `<topic>-podcast-pilot.md`
Include:
- Goal and companion-file note (plus target role and posting link in job mode)
- Build status table (notebook | sources | audio status)
- Step-by-step build and listen instructions (see Phase 4 and 5)
- Per episode: format, length, sources with one-line "why," a **focus prompt**, "Listen for" bullets, and an exercise if the user wanted one
- Review questions after the pilot, and a planned list for later episodes
- Sources section with hyperlinks

**Focus prompt pattern** (paste into "What should the AI hosts focus on in this episode?"):
> Explain/teach [concept] using these sources. [Contrast X with Y if useful.] Then use the bridge document to [connect to the user's experience, posed as open questions]. Don't invent numbers, outcomes, or titles that aren't in the bridge document. [Note where the field is contested rather than presenting one view as settled.] End with [a takeaway]. Keep it under [N] minutes.

**Role-fit episode prompt (job mode, Episode 0):**
> Explain what this role is responsible for, using the job posting and the other sources. [Contrast it with nearby roles the user might confuse it with.] Then use the bridge document to discuss which of the posting's responsibilities [Name] already performs, which they partly perform, and which they haven't done. [Name] has never held [title they haven't held], so don't call them one. Don't invent numbers or outcomes that aren't in the bridge document. End with the three biggest gaps between [Name]'s experience and the posting, and the strongest stories to lead with. Keep it under 20 minutes.

Match prompts to the interview: audience level, learning style (stories vs. frameworks), format, and the job-angle choices (fit/gap, skills, interview prep, company).

### Bridge doc (only if personal tie-in = yes): `<topic>-podcast-bridge.md`
- Header instructions to the hosts: use only these facts; don't invent; ask rather than conclude when ambiguous; don't assign titles the person hasn't held. Add the user's truth guardrails from Round 1b.
- Who the person is, relevant work, stories grouped by episode, and known gaps.
- **Job mode:** build it from the resume (and cover letter, LinkedIn, or other materials the user chose). Use the resume's verified wording; don't upgrade claims. Map stories to the posting's key requirements. Reuse a prior bridge doc for the same person when one exists, and update only the role-specific parts.
- **Privacy:** strip contact details (phone, email, address, LinkedIn URL), internal project or tool names, salary or compensation, and sensitive personal info before anything goes into a notebook. Don't paste a raw resume file as a source; paste the cleaned bridge text. Confirm the bridge content with the user before it goes into any notebook.

If a Project is attached, save both docs there; otherwise write them as files and send them.

---

## Phase 4: Build in Gemini Notebook (optional, ask first)

Ask: "Want me to build the notebooks in your browser, or will you do it from the steps?" Only drive the browser on a yes.

**Setup**
- Use the browser the session provides (built-in browser pane or Claude in Chrome); read that browser's skill first.
- Open https://notebook.google.com (old notebooklm.google.com redirects there). If it lands on /trynow, the user isn't signed in **in that browser**. Ask them to show the browser pane and sign in themselves. Never enter passwords.

**Per episode**
1. Click **New notebook**. The add-source dialog opens immediately.
2. **Websites** → paste all web and YouTube URLs (including the job posting in job mode), one per line → **Insert**. Wait ~8 seconds.
3. **Add source** → **Copied text** → paste the bridge doc → **Insert**.
4. **Rename after adding sources.** New notebooks auto-title from their sources and overwrite an earlier rename. Click the title textbox at the top, select all, type `<Prefix> Ep N` (job mode: include the company, e.g., `Acme PM Ep 0`), press Tab. Never type into the "Discover sources" box under Add sources; that launches a web search. If it happens, click Delete → Confirm to discard the suggestions without importing.
5. Spot-check risky sources: open them in the Sources panel and confirm text came through.
6. **Studio** tab → **Audio Overview** tile → **Customize Audio Overview** dialog. Set format and length (Deep Dive / Default are preselected), paste the focus prompt.
7. Check the **AI Usage** meter. Click **Generate now**; if over the limit, only **Generate later** appears, which schedules it for the next reset. Never click upgrade links.

**Browser automation notes (from the first build)**
- Coordinate clicks from scaled screenshots may miss. Prefer element refs (find/read_page) or JavaScript clicks on buttons matched by text or aria-label (e.g., `[aria-label="Audio Overview"][role=button]`, buttons with text "Insert", "Generate now").
- Fill textareas with form_input by ref, then click Insert via JS.
- There can be several overlay containers; target `mat-dialog-container` to find the active dialog.
- After each step, verify with page text (source count, "Generating Audio Overview...", "Scheduled for after...").

Update the plan doc's build status table when done.

---

## Phase 5: Listen on the phone

Give the user these steps:
1. Install **Gemini Notebook** (developer: Google; iOS 17+ / Android). Free; in-app purchases are optional Google AI plans.
2. Sign in with the same Google account. Notebooks sync.
3. Open the notebook → play → **Download** for offline; it keeps playing in the background.
4. Optional: **Join** to ask the hosts a question (job mode: "How would I answer an interview question about this?").
5. Remove downloads when done.

Notes:
- Apple Podcasts listing is free but requires a third-party RSS host and is public. Not recommended for personal learning episodes, especially with a bridge doc or resume content.
- To use another player (e.g., Overcast), download audio from the desktop site; the mobile app may not export files.
- Treat the audio as a first pass. Hosts can blur or invent; the linked sources are the record. In job mode, don't reuse anything from the audio in a resume or interview answer until it's checked against the resume and posting.

---

## Finish

Reply with: a status table (notebook, sources, audio status), anything that went wrong and how it was handled, and one next step. Don't recap every click.