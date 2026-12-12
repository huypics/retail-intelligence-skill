# ChatGPT compatibility

ChatGPT currently does not provide a general flow for installing a personal Skill directly from a public GitHub repository URL.

## Personal Skills

Use the Skills customization flow supported by the user's ChatGPT account. If that flow requires a file, provide a compatible skill package through the UI. The skill must not claim that a remote GitHub installation has occurred.

## Remote MCP apps

ChatGPT workspaces that allow custom MCP apps can connect to a public HTTPS MCP endpoint. Retail Intelligence does not currently publish an MCP endpoint. Do not configure a guessed URL or claim this connection is available until a server has been implemented, secured, and verified.

## GitHub app

The GitHub app can provide access to a repository when the user authorizes it. Repository access is not the same as installing a personal Skill; treat it as a source-reading workflow.
