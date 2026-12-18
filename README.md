# ABMeter plugin for Claude

ABMeter runs A/B experiments and feature flags. This repository is a Claude plugin marketplace with one plugin, [abmeter](plugins/abmeter/README.md): the ABMeter MCP server plus skills to get started, design an experiment, analyze a running one and conclude it.

## Install in Claude Code

```
/plugin marketplace add abmeter/abmeter-claude-plugins
/plugin install abmeter@abmeter
```

Then run `/mcp`, select `abmeter` and sign in to ABMeter in the browser that opens. Start a new session and ask, for example:

- Load the ABMeter sample data and show me what is in it.
- Has any running experiment in demo-space reached significance?
- Design an A/B test for a green checkout button.

For a decision that changes what your users see, such as starting an experiment or turning on a flag, Claude opens the ABMeter website for you to confirm. See [A person decides](https://abmeter.ai/principles/a-person-decides).

## Links

- Website: https://abmeter.ai
- Setup MCP Connection: https://abmeter.ai/lab/connect-mcp
- Privacy: https://abmeter.ai/privacy
- Terms: https://abmeter.ai/terms
