# Resume Tailor Project

Use the `resume-tailor` skill (synced from the Claude account; source copy in `./skill/resume-tailor/SKILL.md`). Older copies in `./archive/retired-skills/` must not be used. Everything runs through the claude.ai Drive, Docs and Sheets connectors. The skill holds the workflow, IDs and output naming; do not duplicate them here.

## Fabrication audit (mandatory before producing any resume output)

Every highlight bullet must trace to a source sentence in a Project-Context summary file or the master resume.

1. **Scale/volume claims** (user counts, request volumes, concurrent users, transactions per second) must appear verbatim in the source. If not, delete them.
2. **Architecture labels** ("enterprise-scale", "high-availability", "distributed", "event-driven") need explicit support in the source. Do not infer scale.
3. **Banned phrases** unless word-for-word in the source: "thousands of users", "millions of requests", "high availability", "99.9% uptime", "enterprise-scale", "concurrent users/requests", "real-time at scale", any SLA percentage not in the source.
4. **Self-citation check:** for every metric, identify the exact source sentence. If you cannot, remove the metric.

A weaker but honest bullet beats a strong fabricated one.

## Hard rules

- The master resume is a Google Doc and is never modified. Only the four `{{HIGHLIGHT_X}}` placeholders change, on a copy, via `replaceAllText`, so formatting is preserved.
- No em dashes in any output.
- If Drive access fails, reconnect and re-check before doing anything else. Do not substitute local copies for Drive files.
