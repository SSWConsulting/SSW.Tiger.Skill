# SSW Tiger - Meeting Dashboard Skill

**Turn meeting transcripts into brutally honest, insight-rich dashboards with Claude Code.**

![SSW Tiger dashboard example](docs/images/tiger-example.png)

Give Claude Code a `.vtt` transcript and it runs 5 analysis agents, reconciles their findings, and builds a multi-tab HTML dashboard on your own machine.

## Quick start

You need [Claude Code](https://code.claude.com/docs/en/quickstart) and a meeting transcript. `.vtt` works best because it has timestamps and speaker names.

```bash
git clone https://github.com/SSWConsulting/SSW.Tiger.Skill.git
cd SSW.Tiger.Skill
claude
```

Try it with the included sample meeting (the people and company are made up):

```
Process examples/sample-sprint-review.vtt for project northwind-website, meeting date 2026-03-12
```

Then use your own. You can drag the file into the terminal to paste its path:

```
Process this transcript for project-alpha, meeting date 2026-03-19: /path/to/meeting.vtt
```

A full run takes a while: the 8-minute sample took between 20 and 40 minutes in our tests.

The dashboard is saved to `projects/{project}/{meeting-id}/dashboard/index.html`. Open it in your browser. You need to be online, because it loads its styling and fonts from public CDNs.

## What you get

| Tab | Content |
|-----|---------|
| **Overview** | Summary, key decisions, done this sprint, next steps, hard truths |
| **Timeline** | Who spoke when, meeting segments, time waste |
| **People & Roles** | Contribution, strengths and feedback for each person |
| **Insights** | Team health, elephants in the room, risks, notable moments |
| **Trends** | Accountability, recurring issues and predictions |

Trends compares a meeting with earlier ones when their analysis is in the meeting's `history/` folder. See `.claude/agents/longitudinal-analyzer.md` for the format. Without it, you get a baseline from the current meeting.

## Skills

| Skill | Use it to |
|-------|-----------|
| `process-transcript` | Run the full analysis and build the dashboard |
| `generate-dashboard` | Build a dashboard from an existing analysis |
| `analyze-meeting` | Extract a summary, decisions and action items |
| `organize-transcript` | File a transcript into a project folder |
| `list-projects` | See your projects and meetings |

## Optional: invite list

An `attendees.json` file in the meeting folder helps with misspelled names, and with people who shared a meeting room device. Profile photos come from [SSW People](https://www.ssw.com.au/people), and anyone without an SSW profile gets their initials.

```json
{
  "invitees": [
    { "derivedName": "Priya Sharma" },
    { "derivedName": "Bob Northwind" }
  ]
}
```

## Privacy

- Your transcript is sent to Claude for analysis, under the terms of your Claude account.
- Transcripts and dashboards stay in `projects/`, which Git ignores.
- The dashboard gives candid feedback about named people. Make sure participants know, and think about who you share it with.
- Claude is told to replace client names with "Client A", "Client B" and so on. Check this before you share a dashboard.

## Make it your own

Ask Claude Code for the change you want, for example "make the tone softer" or "rebrand this for Acme". Or edit the files directly:

- `CLAUDE.md` - dashboard structure and rules
- `.claude/agents/*.md` - what each analyst looks for, and its tone
- `templates/dashboard.html` - look and layout

## License

[MIT](LICENSE). The license doesn't cover the SSW name or logos.

---

Built by [SSW](https://www.ssw.com.au). Find out more at [sswtiger.com](https://sswtiger.com).
