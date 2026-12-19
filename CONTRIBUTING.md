# Contributing

Thanks for helping improve `agentmd-lint`. Small, focused changes are easiest
to review. Please include tests for behaviour changes and update the README
when a check, option, or exit code changes.

## Local setup

```sh
python -m pip install -e ".[test]"
python -m unittest discover -s tests -v
python -m agentmd_lint.cli tests/fixtures/good/AGENTS.md
```

The runtime package is intentionally dependency-free. Please keep it that
way unless a dependency removes substantial complexity and the trade-off is
discussed first.

## Good first issues: new rules and refinements

These are suitable starting points because each can be implemented as one
small check with fixtures:

- Warn when an instruction file has no project overview or purpose section.
- Detect placeholder text such as `TODO`, `TBD`, or `lorem ipsum`.
- Detect repeated headings with the same normalised title.
- Flag absolute local paths such as `/home/name/project` or `C:\Users\name`.
- Flag URLs that use plain `http://` where `https://` is expected.
- Detect empty sections: a heading followed immediately by another heading.
- Warn about very long paragraphs that may be hard for agents to follow.
- Detect inconsistent command formatting, such as mixed package managers.
- Add conflict heuristics for `ask before editing` versus `edit autonomously`.
- Add conflict heuristics for `always add tests` versus `do not add tests`.
- Recognise additional section names, such as `Verification`, `Guardrails`,
  `Repository map`, and `Definition of done`.
- Support checking links to directories as well as files in more cases.
- Add a fixture based on a real false positive, with private details removed.

When adding a rule, explain:

1. What problem it catches.
2. Whether it should be an error or a warning, and why.
3. At least one positive fixture and one nearby false-positive case.
4. How a user can fix the finding.

## Pull requests

- Keep each pull request to one rule or one coherent fix.
- Do not include secrets, private repository paths, or copied proprietary
  instruction files in fixtures.
- Run `python -m unittest discover -s tests -v` before submitting.
- Mention any heuristic limits honestly in the README or code comments.
