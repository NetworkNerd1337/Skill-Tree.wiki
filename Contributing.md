# Contributing

Skill Tree is a small repo with a simple rule: a contribution
is a folder. If you can write clear instructions in Markdown,
you can contribute.

## Adding a skill

1. Pick a branch under `skills/` that matches the topic, or
   create a new branch folder for a new topic.
2. Copy an existing skill folder and rename it to the new
   skill name.
3. Rewrite `SKILL.md` completely. Do not leave any text from
   the skill you copied.
4. Add every supporting file the skill needs as a leaf, and
   link to each leaf from the body of `SKILL.md`.
5. Add one line for the skill in `SKILLS.md`.
6. Run the checks:

   ```bash
   python3 tools/skill-check.py
   pytest
   ```

   Both must pass before you open a pull request.

## Fixing a skill

Small fixes are welcome: a wrong step, a broken link, a
clearer example. Bump the `version` in the frontmatter when
the meaning of the instructions changes. A typo fix does not
need a version bump.

## Writing rules

- Write in your own words. Do not copy text from other
  projects' documentation, and do not paste in content written
  by another tool and left unedited.
- Plain language, direct orders to the agent. Short sentences.
  Say what to do, in what order, and how to check the result.
- Every claim a skill makes about a tool or a command should
  be something you have actually run or checked.
- No attribution lines in any file. The repo reads as one
  project.

## Pull requests

One skill per pull request, or one fix per pull request. Say
what you changed and why, and paste the output of the
validator and the test run.

The full contributing guide is in the repo at
[CONTRIBUTING.md](../../CONTRIBUTING.md).

Next: [Roadmap](Roadmap)
