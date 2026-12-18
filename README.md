# Samautomation Workflows

Build or repair importable n8n workflow JSON, check its structure and test valid, duplicate and invalid events in isolation. Includes a read-only checker and a manual fixture tested on n8n 2.23.4. No account connection, network requests or activation by the bundled checker.

Install the plugin archive in a host that supports Agent Plugins, or load `skills/n8n-workflow-check/SKILL.md` in a compatible skill host. It works without a Samautomation account. Python 3 is required for the optional checker. See the skill for commands and interpretation.

Source and examples are MIT licensed. This is an independent plugin; it is not an official n8n or Lovable integration. No production service is activated by installation.

## Try it on one workflow

Export an inactive workflow from n8n and remove credentials and personal data. Attach the JSON and ask:

> Check this workflow for broken node connections and missing parameters. Show the smallest correction, then give me one valid event, one duplicate event and one invalid event to test before activation.

After changing a node or upgrading n8n, run the same three events again and compare the results. A structural check does not prove that an external service accepted a request; verify that separately in the test execution.

## Try a concrete data check

The included [stalled-parcel example](skills/n8n-workflow-check/assets/stalled-parcels.json) accepts a synthetic order list and a reference date. It selects shipped orders with a tracking scan at least five days old. Open Example input, run it manually and inspect Process data: the sample returns one alert for order-1, eight days since its scan.

This example was executed in isolated n8n 2.16.0. It has no network calls, credentials or automatic trigger. It does not retrieve orders, query a carrier or send customers messages. Replace the sample only after checking its output; real shop integrations require separate configuration and authorization.

Run the local regression checks:

```sh
python3 -m unittest discover -s tests -v
```

[Privacy](PRIVACY.md) · [Support](https://github.com/smrht/samautomation-workflows/issues) · [Project](https://samautomation.work)
