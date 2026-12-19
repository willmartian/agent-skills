# Claude Code plugins

A [Claude Code](https://claude.com/claude-code) plugin marketplace by Will
Martin.

```
/plugin marketplace add willmartian/claude-plugins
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
