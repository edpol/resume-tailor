# Resume Tailor Project

## Skills

### anthropic-skills:resume-tailor
**Location**: synced from the Claude account. This is the only active resume-tailor skill; older copies are in `./archive/retired-skills/` and must not be used.

A skill for tailoring your resume to match specific job descriptions.

## Resume Writing Rules

### Fabrication audit -- mandatory before producing any resume output

Every highlight bullet must trace to a source sentence in the master resume or a
project summary file. Before finalizing any bullet:

1. **Scale/volume claims** -- user counts, request volumes, concurrent users,
   transactions per second MUST appear verbatim in the source. If not, DELETE IT.

2. **Architecture labels** -- "enterprise-scale", "high-availability", "distributed",
   "event-driven" require explicit support in the source. Do not infer scale.

3. **Banned phrases** (unless word-for-word in source resume):
    - "thousands of users" / "1000s of users" / "millions of requests"
    - "high availability" / "99.9% uptime" / "enterprise-scale"
    - "concurrent users" / "concurrent requests" / "real-time at scale"
    - Any SLA percentage not cited in the source

4. **Self-citation check** -- for every metric, identify the exact source sentence.
   If you cannot find it, remove the metric from the bullet.

A weaker but honest bullet is always better than a strong fabricated one.

**⚠️ MANDATORY PRE-FLIGHT CHECKLIST**

**DO NOT RUN THIS SKILL WITHOUT COMPLETING THIS CHECKLIST FIRST AND SHOWING IT TO THE USER.**

Before running `anthropic-skills:resume-tailor`, you must:
- [ ] Confirm Google Drive read/write access is still live: run `mcp__google-drive__authGetStatus` (status ok, full `drive` scope granted, no missing scopes) and `mcp__google-drive__authTestFileAccess` on the master resume File ID. If either fails, reconnect with `mcp__google-drive__manage_accounts` (action `add`, account_id `edpol`) and re-check before doing anything else. Do not substitute local copies for Drive files.
- [ ] Have read `/Users/edpol/.claude/projects/-Users-edpol-Documents-Claude-Resume/memory/resume_format_critical.md` in this conversation
- [ ] Confirm: Master resume is a Google Doc (File ID: 1MKwQGPBYgMmxR1kEF3cdOMHJQd27nv6WVAbggV8hsHs) - single source of truth for content and format
- [ ] Confirm: You will use findAndReplaceInDoc or the Google Docs update tool with replaceAllText to update only the {{HIGHLIGHT_X}} placeholders, preserving all formatting
- [ ] Confirm: You will show this completed checklist to the user before proceeding with the skill

**If you cannot complete all items above, STOP and ask the user for clarification.**

This error has occurred 10+ times. This checklist prevents it from happening again.

---

**What this skill does:**
- Parses job descriptions to identify key requirements and keywords
- Reads the Resume-Master Google Doc
- Reads every project summary in Drive `Jobs/Project-Context`
- Produces a gap analysis showing strengths and areas to address
- Fills the four HIGHLIGHTS placeholders with the best-matching accomplishments
- Gives an AI evaluation score (in the gap analysis and at the end of the response)
- Saves the tailored resume, gap analysis, and job description to Google Drive

**When to use**: Mention a job description, say you're applying for a role, or ask to tailor your resume for a specific position. The skill can be invoked with `/anthropic-skills:resume-tailor`.

**Output Naming Convention**:
- Tailored resume (Google Doc): `Edward Pol Resume - <CompanyName>`
- Gap analysis (Google Doc): `Gap Analysis - <CompanyName> <RoleTitle>`
- Job description (Google Doc): `Job Description - <CompanyName>`

**Key features**:
- No em-dashes in output (uses commas and colons instead)
- Action-oriented bullet points with strong verbs
- Never fabricates experience—gaps are noted honestly
- All output saved to Google Drive for easy access
- Preserves your original resume; only updates HIGHLIGHTS section
- **CRITICAL: Must use `findAndReplaceInDoc` or the Google Docs update tool with `replaceAllText` to preserve all formatting—this is non-negotiable**

## Google Drive Output
- **Jobs Folder ID**: `1QxNLUAt7--Z65vaUY3w__gbsNdb6i25t` — Where tailored resumes and gap analyses are saved

## Google Drive Files
- **Resume-Master** (File ID: `1MKwQGPBYgMmxR1kEF3cdOMHJQd27nv6WVAbggV8hsHs`) — Single source of truth for all resume content and formatting (Google Doc)

## Project Context
- Drive folder `Jobs/Project-Context` (ID: `1qKLxOUDETKxLFn8MPH9hOi-fNdDgbnZA`): `summary-<company>.md` files, the source for highlights
