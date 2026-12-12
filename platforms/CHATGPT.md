# ChatGPT compatibility

ChatGPT supports online installation through workspace plugin marketplaces imported from GitHub. Importing a marketplace is an admin action; members then install the plugin from the workspace directory according to workspace policy.

## ChatGPT workspace plugin

1. Open **Admin Console → Plugins → Add → Import marketplace**.
2. Use `https://github.com/huypics/retail-intelligence-skill` as the source.
3. Set the path to `.agents/plugins` and import the marketplace.
4. Review the imported plugin, configure availability, and install it from the workspace directory.

This flow requires a workspace plan and role that permit marketplace management. Importing from GitHub does not grant access to any private knowledge base.

## Codex desktop

Add the marketplace from the command line:

```sh
codex plugin marketplace add huypics/retail-intelligence-skill --sparse .agents/plugins
```

After adding the source, install Retail Intelligence from the Plugins Directory.

## Personal Skills

Personal Skills are a separate feature. If the user wants a personal Skill rather than a workspace plugin, use the account's supported Skills flow. Do not claim that installing the workspace plugin installed a personal Skill.
