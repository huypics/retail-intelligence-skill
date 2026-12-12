# Retail Intelligence

Portable retail advisory skill for Google Antigravity, Claude, Gemini CLI, and ChatGPT.

This public release contains the skill instructions and platform manifests only. It does not include Project X's private Knowledge Base, credentials, user data, or the contents of ai.huy.pics.

## Install online

### Google Antigravity

Install this GitHub plugin from the Antigravity app's Plugins panel, or run:

```sh
agy plugin install https://github.com/huypics/retail-intelligence-skill
```

### Claude Code

Add the repository as a marketplace and install the plugin:

```text
/plugin marketplace add huypics/retail-intelligence-skill
/plugin install retail-intelligence@retail-intelligence
```

### Gemini CLI

Install the extension from GitHub:

```sh
gemini extensions install https://github.com/huypics/retail-intelligence-skill
```

### ChatGPT

Workspace admins can import the ChatGPT marketplace directly from this GitHub repository:

1. Open **Admin Console → Plugins → Add → Import marketplace**.
2. Set **Source** to `https://github.com/huypics/retail-intelligence-skill`.
3. Set **Path** to `.agents/plugins` and import the marketplace.
4. Review the imported plugin, set its workspace availability, and install it.

For Codex desktop, add the GitHub marketplace from the command line:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill --sparse .agents/plugins
```

Personal Skills and workspace plugins have different installation flows. GitHub marketplace import requires a ChatGPT workspace role with permission to manage plugins; availability depends on the plan and workspace policy.

## What it does

- Advises on retail, grocery, eCommerce, omnichannel, inventory, fulfillment, merchandising, CRM, and retail analytics.
- Connects customer value, commercial outcomes, and operating constraints.
- Separates verified facts, assumptions, hypotheses, and proposals.
- Recommends measurable actions with useful KPIs and guardrails.
- Uses the language of the user's request.

## Knowledge Base and privacy

The public skill includes generalized retail principles only. It does not bundle private or draft Project X knowledge. Private knowledge must be retrieved through an authenticated, approved connection; do not copy private records into a public installation.

## Version

See `manifest.json` for the release version and compatibility metadata.
