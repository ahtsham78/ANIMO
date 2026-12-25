# ANIMO — Cinematic 2D Anime Skill

A reusable Claude Skill for creating original ANIMO YouTube Shorts with a consistent cinematic 2D anime identity.

## What's included
- `SKILL.md` — main skill instructions Claude follows.
- `references/style-bible.md` — detailed permanent ANIMO art direction.

## Install in Claude Code (Windows PowerShell)

Make sure Git and Claude Code are installed. Then run:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
git clone https://github.com/YOUR-USERNAME/ANIMO.git "$HOME\.claude\skills\animo"
```

Replace `YOUR-USERNAME` with your GitHub username. Restart Claude Code. The skill should be available as `/animo`, and Claude may also load it automatically when relevant.

## Install in Claude Code (macOS/Linux)

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/YOUR-USERNAME/ANIMO.git ~/.claude/skills/animo
```

Restart Claude Code.

## Use it

In Claude Code, type:

```text
/animo
```

Then provide a topic or script, for example:

> Create a 45-second emotional mystery Short about a boy who finds a hidden door under his school. Narration in Roman Urdu.

## Update later

From inside the installed skill folder:

```bash
git pull
```

## Use with Claude web app

Claude web app skill upload is separate from GitHub installation. Package the skill folder as a ZIP and upload it through Claude's Skills settings if custom Skills are available on your plan. Claude Code can load the skill from the local folder as shown above.

## License

MIT. You may adapt this skill for your own ANIMO workflow.
