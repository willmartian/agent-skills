# Will Martin's Claude Code Plugins

A marketplace of Claude Code plugins by Will Martin.

## Installation

Add this marketplace to your Claude Code installation:

```bash
/plugin marketplace add willmartian/claude-plugins
```

## Available Plugins

### ng-explorer

Search and explore Angular components, services, directives, and other constructs using Compodoc documentation.

**Install:**
```bash
/plugin install ng-explorer@willmartian-plugins
```

**Usage:**
```bash
/ng-explorer [query] [--type component|injectable|directive|pipe|module|class] [--verbose] [--exact]
```

**Repository:** [willmartian/ng-explorer](https://github.com/willmartian/ng-explorer)

## Adding More Plugins

To add a new plugin to this marketplace:

1. Create your plugin repository with `.claude-plugin/plugin.json`
2. Add it to `.claude-plugin/marketplace.json` in this repository
3. Commit and push the changes

## License

Individual plugins may have their own licenses. See each plugin's repository for details.
