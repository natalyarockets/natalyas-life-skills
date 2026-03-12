# Claude Skills

Prompt files that give Claude specific capabilities. Each file is self-contained — download the ones you want and use them with Claude (CLI, API, or Projects).

## Skills

| Skill | What it does |
|-------|-------------|
| [conference-dossier.md](conference-dossier.md) | Builds a prioritized networking dossier for a conference — researches attendees, tiers them by your goals, writes personalized conversation openers, and generates a PDF with photos. |
| [linkedin-job-alert.md](linkedin-job-alert.md) | Analyzes LinkedIn job alert emails against your target profile. Identifies strong fits, flags interesting-but-not-obvious listings, and tracks market signals (which titles and domains are hot). |

## How to use

**Claude Code (CLI):** Point to the file in your project or paste its contents when starting a conversation.

**Claude Projects (web):** Copy the file contents into your Project's custom instructions.

**API / system prompt:** Use the file contents as a system prompt or append to one.

Each skill has a `## Candidate Profile` or `## Workflow` section at the top — fill in your own details before using.
