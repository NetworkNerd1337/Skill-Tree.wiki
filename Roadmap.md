# Roadmap

These are ideas under consideration, not promises. The order
below is roughly the order they would be tried, and any of
them can be dropped if it turns out to be a bad idea.

## Next

- **More example skills.** New branches for topics the current
  tree does not cover, for example writing, data work, and
  security. Each one follows the same format and ships with a
  leaf.
- **A worked session log.** A short example of a full session:
  the request, which skill the agent loaded, what it did, and
  what it said about its choice. Useful for people who learn
  by watching.
- **A search helper.** A small script that takes a
  plain-language request and lists the skills whose
  descriptions match it, so a user can see what the agent
  would load before asking.

## Later

- **Sharing a branch between trees.** A documented way to copy
  a whole branch from one tree into another, including the
  trunk lines, so teams can pass skills around without
  forking the whole repo.
- **Skill versioning guidance.** Rules for when a skill change
  is a patch, a minor version, or a breaking change, and how
  a user decides whether to take the new version.
- **A second language.** One example skill written in a
  language other than English, to prove the format does not
  depend on English wording.

## Not planned

- A registry or package manager for skills. Grafting is
  copying a folder. That is the whole install story, and it
  is staying that way.
- A runtime or server for skills. The filesystem is the
  runtime.
- Paid skills or a marketplace. The tree is free.

The full roadmap is in the repo at
[ROADMAP.md](../../ROADMAP.md).

Next: [Reading Order](Reading-Order)
