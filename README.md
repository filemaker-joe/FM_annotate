# FM_annotate

A Claude skill that fills in the descriptive metadata of a FileMaker 26 file so AI tools can read it: DDL annotations, friendly (display) names, and field comments.

AI tools that work on a FileMaker file read the data definition language (DDL), the text listing of its tables and fields. A field called `Status` tells an AI nothing. The same field with a note listing its valid values tells it what it may write. This skill writes that note, a short readable name for exports, and a structured comment, for every field.

The ADK `filemaker` command line tool can set a field's comment. It has no way to set an annotation, and neither the XML patch route nor the MBS plug-in can either. The skill sets annotations and display names by driving Manage Database on a Mac.

Read the full write-up, install steps and FAQ: [FileMaker 26 field annotations for AI](https://worldcloud.com/agentic-development-kit/ai-annotations.html).

## What is in this repository

| Path | What it is |
|---|---|
| `.claude/skills/filemaker-ddl-annotations/SKILL.md` | The skill: rules, procedure, verification and gotchas |
| `.claude/skills/filemaker-ddl-annotations/scripts/annotate_fast.applescript` | Writes the annotation and display name for every field of one table |
| `.claude/skills/filemaker-ddl-annotations/scripts/build_ddl_annotations.example.py` | Example generator for annotation text |
| `.claude/skills/filemaker-ddl-annotations/scripts/build_field_comments.example.py` | Example generator for field comments and readable names |
| `white-paper/Comments_and_Annotations_in_FileMaker_26_White_Paper.docx` | Five-page white paper: why metadata matters and how the tool works |

The two generator scripts are worked examples from one project. They hold that project's dictionaries and read inputs that are not in this repository, so adapt them rather than run them as they are.

## Install in Claude Code

Download the repository (Code, then Download ZIP on GitHub) or clone it:

```bash
gh repo clone filemaker-joe/FM_annotate
```

Copy the skill folder into a project's skills folder, or into your user skills folder to use it everywhere:

```bash
mkdir -p ~/.claude/skills && cp -R FM_annotate/.claude/skills/filemaker-ddl-annotations ~/.claude/skills/
```

Start a new Claude Code session, then ask for the skill by name or describe the job.

## Requirements

- **macOS only, for now.** The script drives FileMaker Pro through the System Events accessibility interface. There is no Windows version yet.
- FileMaker Pro 26.0.1 or later.
- Accessibility permission for the app that runs the script.
- Any tool that automatically cancels unknown dialogs must be off while the script runs. It closes Manage Database and breaks the run.
- The ADK `filemaker` command line tool, for comments.
- An account with Full Access to the file.

## Use it safely

1. Work on a copy of the file first.
2. Review the generated text before anything is written. Wrong text misleads an AI more than blank text.
3. Run the script in `dry` mode and check the field counts.
4. Back up the real file while it is closed.
5. Write all tables in one Manage Database session. The script stops at the first error, and nothing is saved until you click OK once at the end.
6. Verify with the `FieldAnnotation` function and by reading the display-name calculation back.

Never put a password or key into an annotation or comment.

## More

Read `SKILL.md` for the TSV format, the text rules and the UI details. The white paper explains the reasoning and the results on a 166-field file.
