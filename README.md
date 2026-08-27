# promptcrate

Curated system prompts I actually use day to day

## Install

```bash
# no dependencies - browse the prompts/ folder
```

## Examples

```bash
# copy a prompt into your system message
cat prompts/senior-reviewer.md
```

## Highlights

- One prompt per file, easy to diff and review
- index.json for programmatic access
- Tested against GPT and Claude models
- Each prompt has usage notes and known failure modes

## Project structure

```text
├── .github/
│   └── dependabot.yml
├── docs/
│   ├── configuration.md
│   ├── development.md
│   ├── faq.md
│   ├── roadmap.md
│   └── usage.md
├── examples/
│   └── quickstart.md
├── prompts/
│   ├── eli-junior.md
│   ├── rewrite-pass.md
│   ├── senior-reviewer.md
│   └── sql-helper.md
├── .editorconfig
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
└── index.json
```

## Known issues

- none reported yet (surprisingly)

## License

MIT - see [LICENSE](LICENSE).
