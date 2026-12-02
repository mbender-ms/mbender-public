# Learning Podcast Builder

**File:** [SKILL.md](./SKILL.md)  
**Purpose:** Turn a learning topic into a private, multi-episode podcast using Gemini Notebook Audio Overviews, with optional job-role preparation and personal experience tie-ins.  
**Audience:** Anyone learning a new subject, filling skill gaps, or preparing for a specific role.

---

## What this skill does

Interviews you about your goals, researches sources, and creates an episode plan with focused prompts. With your approval, it can also build the notebooks in your browser.

Two modes:

- **General learning:** A series matched to your starting level, preferred format, and learning style.
- **Job preparation:** A series connecting a job description to your resume and real experience. Episode 0 covers role fit, partial matches, and gaps; later episodes teach the skills the posting emphasizes.

**Core rule: interview first, build last.** Research and notebook creation wait until you confirm the interview summary.

---

## Requirements

| Requirement | When needed |
|---|---|
| Current [Claude Desktop](https://claude.com/download) with Cowork access on an eligible paid plan | The Claude Cowork workflow described below |
| [SKILL.md](./SKILL.md) available to the Cowork task, plus access to a folder for generated documents | Interview, source research, and saving the plan and bridge documents |
| A Google account with access to [Gemini Notebook](https://notebook.google.com) | Creating notebooks and generating audio |
| Claude in Chrome connected to Claude Desktop, or Cowork's built-in browser | Optional assisted notebook creation; manual instructions are also provided |
| Permission to use browser tools and the notebook site | Browser-assisted building; managed accounts may require administrator approval |
| A job posting and resume or other relevant career materials | Job preparation with a specific posting and experience mapping |
| Gemini Notebook mobile app, signed in with the same account | Optional phone listening and offline downloads |

You sign in yourself. The assistant does not enter passwords or select paid upgrades.

---

## Set up Claude Cowork

### 1. Prepare Claude Desktop and the skill

1. Install or update Claude Desktop, sign in to your Claude account, and open Cowork. Some versions combine Chat and Cowork into one experience.
2. Make [SKILL.md](./SKILL.md) available to the task through your supported skill-loading workflow, or attach it and explicitly tell Claude to follow it.
3. Give the task access to a dedicated working folder where it can save the podcast plan and optional bridge document. Provide only the source materials needed for this task.
4. Choose one browser setup below. Keep Claude Desktop open and online during setup and the assisted build; keep Chrome open too if using the extension.

### 2. Option A: Connect Claude in Chrome

Use this route when you want Claude to work in Chrome with your existing website sessions.

1. Open **Google Chrome** and install the official [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn).
2. Open the extension, sign in with the Claude account you use in Claude Desktop, and grant the required extension permissions. Pin it to the toolbar for easy access.
3. In Claude Desktop, open **Settings > Customize > Connectors**, find **Claude in Chrome**, select **Configure**, and enable the connector.
4. Enable Claude in Chrome for the current conversation if it is not already enabled. In **Settings > Cowork > Preferred browser**, select **Chrome (Claude in Chrome)** if that setting is available.
5. In the Chrome profile containing the extension, open [Gemini Notebook](https://notebook.google.com) and sign in to the Google account that should own the notebooks. Complete any multifactor authentication yourself.
6. Approve access to the notebook site when Claude requests it. On a managed account, ask your administrator if extension installation, the connector, or site access is blocked.

### 3. Option B: Authenticate in Claude Desktop's built-in browser

Use this route when you want a separate browser inside Cowork. The Chrome extension is not required.

1. In Claude Desktop, open **Settings > Cowork > Preferred browser** and select **Built-in browser**.
2. Ask Claude to open [Gemini Notebook](https://notebook.google.com) in the built-in browser without creating or changing anything yet.
3. Show the browser side panel and take over to sign in to Google yourself. Complete any password, account-selection, or multifactor authentication steps, then hand control back to Claude.
4. Confirm the notebook home page appears under the intended Google account.

**Signing in to Claude Desktop is not the same as signing in to Google.** The built-in browser has a separate session from your regular Chrome, Edge, or Firefox window. Being signed in there does not automatically authenticate the browser Claude is using. If the notebook site opens a sign-in or `/trynow` page, finish signing in inside that browser.

Cowork may offer cookie import, but it is optional and depends on platform and organization settings. Direct sign-in in the built-in browser works without importing other browser sessions. Only sign in to sites you intend Claude to access; built-in browser logins can persist across Cowork sessions.

### 4. Check the connection before building

After choosing a browser, use this setup-only prompt:

> Open Gemini Notebook in my selected browser and confirm you can see the notebook home page. Do not create a notebook, upload sources, or generate audio. Pause for me if authentication or permissions are needed.

If Claude cannot access the browser, check the selected browser, connector, extension, and site permissions. If it can access the browser but sees a sign-in page, authenticate in that exact browser session. Do not share passwords or verification codes in chat.

This check only verifies access. Research still waits for the confirmed interview summary, and notebook creation still requires your approval after planning.

Menu labels and availability can vary by version and plan. See Anthropic's [Claude in Chrome setup](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) and [Cowork built-in browser guide](https://support.claude.com/en/articles/16607400-use-the-built-in-browser-in-claude-cowork) for current requirements.

---

## Quick start

After setup, start a Cowork task with the skill available and use a prompt like:

> Use learning-podcast-builder to plan a three-episode pilot about product management for AI products. I know the basics and prefer practical examples for commute listening.

For job preparation:

> Use learning-podcast-builder to help me prepare for this role. Compare the posting with my resume, start with a role-fit episode, and build later episodes around my biggest skill gaps.

The assistant interviews you before researching. You can choose a plan-only handoff or approve browser-assisted notebook creation after reviewing the plan.

---

## How it works

| Phase | What happens |
|---|---|
| **1. Interview** | Establish the topic, goal, starting level, job alignment, format, learning style, episode count, and length. Confirm the summary and proposed episode list. |
| **2. Sources** | Find and verify 2-4 sources per episode, favoring primary and reputable material. Identify import risks and text fallbacks. |
| **3. Documents** | Write the pilot plan and, if requested, a personal bridge document. Get your approval before adding bridge content to a notebook. |
| **4. Build (optional)** | Create one notebook per episode, add sources, configure the Audio Overview, and generate or schedule audio according to available usage. |
| **5. Listen** | Provide phone listening and download instructions, plus questions to help review the pilot. |

### Choices you control

- **Format:** Deep Dive, Brief, Critique, Debate, or a mix by episode.
- **Angle:** Conceptual, practical how-to, case-study driven, or skeptical and evidence-first.
- **Learning style:** Stories, frameworks, comparisons, or reflective questions.
- **Scope:** Episode count, Short/Default/Long length, depth, and build cadence. The recommended starting point is a three-episode pilot.
- **Follow-through:** Optional exercises, a review checklist, and questions for interactive listening.
- **Personalization:** Whether hosts connect concepts to your experience.

---

## Output

| Deliverable | Contents |
|---|---|
| `<topic>-podcast-pilot.md` | Goal, episode plan, sources, focus prompts, listening cues, optional exercises, build/listen instructions, build status, and pilot review questions |
| `<topic>-podcast-bridge.md` (optional) | Approved personal facts, relevant stories, known gaps, and instructions preventing invented claims; job mode maps experience to posting requirements |
| Episode notebooks (optional) | One notebook per episode with sources and a configured Audio Overview |
| Completion summary | A notebook/source/audio status table, problems encountered, and one next step |

Documents are saved in the attached Project when available, or delivered as files otherwise.

---

## Privacy and accuracy

- The bridge document removes contact details, internal project and tool names, compensation, and sensitive personal information before notebook use.
- Raw resumes are not uploaded as sources. Only cleaned, user-approved bridge text is used.
- Personal claims must stay grounded in the supplied materials. Hosts must not invent titles, numbers, or outcomes.
- Private learning notebooks are the intended destination, not a public podcast feed.
- Audio is a first pass, not the source of record. Check claims against the linked sources, resume, and posting before using them in an interview or application.

---

## Known limits

- Browser-assisted building is optional and requires your approval and an authenticated browser session.
- Source imports can miss JavaScript-rendered content, paywalled text, or unavailable transcripts. The workflow checks risky imports and identifies fallbacks.
- Audio generation depends on the account's usage limits. Episodes may need to be scheduled for a later reset.
- Browser controls and mobile features can change. Verify the available options during the build rather than assuming every control is present.
- This skill provides instructions and prompts; it is not a standalone audio generator or podcast publishing service.
