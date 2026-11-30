# PLAYON Creative OS

PLAYON's internal system for making consistent, premium creative: product photos, athlete imagery, short videos and campaign assets. Built by hand first, automated later only where it saves time or money without losing quality.

## How it works, from brief to learning

1. **Truth.** `truth/` holds what is true and approved: brand rules, product facts with how confirmed each one is, and reference packs for each athlete and place. Every image starts here.
2. **Brief.** Each campaign has a folder in `campaigns/` with a brief: who it is for, what we are testing, the concepts and the shot list.
3. **Job.** Each shot becomes a job file in `campaigns/<campaign>/jobs/`: the exact prompt and the reference images to attach.
4. **Make.** The job is run by hand in the chosen AI tool. Every result is saved into `media/raw/` and logged in `log/assets.csv`, with its cost in `log/costs.csv`.
5. **Check.** The best candidates are scored on the QA scorecard in `docs/PLAYBOOK.md`. Failures get a reason code and a fix.
6. **Approve.** The owner looks at the asset and approves or rejects it. Only approved assets move to `media/approved/`.
7. **Finish and export.** Logo, words and price are added from the real artwork. Crops for each placement go to `media/exports/`, with alt text and disclosure.
8. **Learn.** Ad and waitlist results are brought back as a CSV and summarised in the campaign's learnings, which shape the next brief.

## Where things are

| Folder or file | What is in it |
| --- | --- |
| `CLAUDE.md` | Rules for Claude Code in this project |
| `docs/BUILD-BRIEF.md` | The full specification |
| `docs/DECISIONS.md` | Every decision: confirmed, proposed or open |
| `docs/PLAYBOOK.md` | Art direction, claims, disclosure, QA scorecard |
| `docs/WORKFLOW.md` | Step by step: how to run a job by hand |
| `docs/ROADMAP.md` | The stages and where we are |
| `truth/` | Brand, products, athletes, environments |
| `campaigns/` | One folder per campaign |
| `log/` | Asset and cost logs (open in Excel) |
| `media/` | All images, video and audio. Not in git. Back up separately |

## Backup and restore

`media/` is not in git, so it has its own backup in the owner's **personal** OneDrive: `OneDrive\PLAYON\Creative OS media\`. OneDrive syncs that folder to the cloud. The original Logo Kit zip is in `originals\` there.

**Back up** (run in PowerShell after each working session; it copies new and changed files and never deletes anything from the backup):

```powershell
robocopy "$HOME\dev\playon-creative-os\media" "$HOME\OneDrive\PLAYON\Creative OS media\media" /E /XO /R:1 /W:1
```

**Restore on a new laptop:** clone this repository, then copy `OneDrive\PLAYON\Creative OS media\media` back into the project as `media`. The logs record each file's name, so a missing file is easy to spot.
