# Agent skills

Skills for coding agents by Will Martin. They're currently packaged as a
[Claude Code](https://claude.com/claude-code) plugin marketplace:

```
/plugin marketplace add willmartian/agent-skills
```

## Plugins

### [red-green](plugins/red-green)

Build one behaviour at a time through five reviewed steps: discuss it, write
Gherkin scenarios, stub the public API, write failing tests, then implement
without touching any of them. Language-agnostic; progress lives in the Git
staging area, so a build survives a cleared context.

```
/plugin install red-green@willmartian
```

### [ng-explorer](https://github.com/willmartian/ng-explorer)

Search and explore Angular components, services, directives, and other
constructs using Compodoc documentation.

```
/plugin install ng-explorer@willmartian
```

## License

Plugins in this repository are [MIT](LICENSE) licensed. Plugins hosted
elsewhere, like ng-explorer, carry their own licenses.
