# ABMeter

ABMeter runs A/B experiments and feature flags for individuals and small teams without a data scientist. This plugin connects Claude to the ABMeter MCP server and adds four skills: get started, design an experiment, analyze a running one and conclude it.

Claude designs an experiment with you, creates its parameters, variants, metrics and audiences, and reads the results with a two-sample z-test. The decisions that change what your users see, starting or ending an experiment and turning a feature flag on or off, stay with you: Claude opens the page on the ABMeter website where you apply them. See [A person decides](https://abmeter.ai/principles/a-person-decides).

## Install

In Claude Code:

```
/plugin marketplace add abmeter/abmeter-claude-plugins
/plugin install abmeter@abmeter
```

On claude.ai and in Cowork, add ABMeter from the plugin directory, then connect ABMeter under **Connectors** on the plugin's page.

## Sign in

Before Claude can use ABMeter, you sign in to ABMeter in the browser. In Claude Code, run `/mcp`, select `abmeter` and authenticate. On claude.ai and in Cowork, connecting the connector opens the sign-in. A new account is empty: ask Claude to load the sample data, which goes into a separate space called demo-space.

## Try it

- Load the ABMeter sample data and show me what is in it.
- Has any running experiment in demo-space reached significance?
- Design an A/B test for a green checkout button.

## What the plugin connects to

The plugin connects to one server, `https://mcp.abmeter.ai`, over MCP with OAuth. It sends the requests Claude makes with the ABMeter tools, such as creating a parameter or reading an experiment's results, and nothing else. The skills are text and run nothing on your machine.

## Links

- Website: https://abmeter.ai
- Setup MCP Connection: https://abmeter.ai/lab/connect-mcp
- Privacy: https://abmeter.ai/privacy
- Terms: https://abmeter.ai/terms
