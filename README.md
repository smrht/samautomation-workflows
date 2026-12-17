# Samautomation Workflows

Build or repair importable n8n workflow JSON, check its structure and test valid, duplicate and invalid events in isolation. Includes a read-only checker and a manual fixture tested on n8n 2.23.4. No account connection, network requests or activation by the bundled checker.

Install the plugin archive in a host that supports Agent Plugins, or load `skills/n8n-workflow-check/SKILL.md` in a compatible skill host. It works without a Samautomation account. Python 3 is required for the optional checker. See the skill for commands and interpretation.

Source and examples are MIT licensed. This is an independent plugin; it is not an official n8n or Lovable integration. No production service is activated by installation.

## Try it on one workflow

Export an inactive workflow from n8n and remove credentials and personal data. Attach the JSON and ask:

> Check this workflow for broken node connections and missing parameters. Show the smallest correction, then give me one valid event, one duplicate event and one invalid event to test before activation.

After changing a node or upgrading n8n, run the same three events again and compare the results. A structural check does not prove that an external service accepted a request; verify that separately in the test execution.

## Need an importable starting point?

The optional [n8n Workflow Vault](https://samautomation.work/workflow-vault/?utm_source=chatgpt&utm_medium=plugin_readme&utm_campaign=samautomation_workflows) offers a Starter pack with 12 workflow JSON files for €29, or all 24 in the €79 Agency pack. Both are one-time purchases. Check the included workflows and setup requirements before buying. The plugin and its checker remain free to use on your own workflows.

Run the local regression checks:

```sh
python3 -m unittest discover -s tests -v
```

[Privacy](PRIVACY.md) · [Support](https://github.com/smrht/samautomation-workflows/issues) · [Project](https://samautomation.work)
