# CanvasConnect

An easy way to connect your Figma canvas to AI agents.

CanvasConnect is a free Mac app that connects Figma to Claude Desktop in a few steps. It takes care of the technical setup, so you can spend your time exploring what's possible.

## What it does

- Checks your existing setup when you open the app and shows anything that needs attention.
- Lets you choose between Southleft's open-source [Figma Console MCP](https://github.com/southleft/figma-console-mcp) and [Figma's own MCP server](https://developers.figma.com/docs/figma-mcp-server/).
- Takes care of installation and configuration through a simple stepped process.
- Installs and updates Node.js for you.
- Helps you find and install the Figma plugin.
- Checks for the latest Figma Console MCP release, so your connection stays up to date.
- Makes it easy to reconnect when needed.

## Security

- Your Figma access token is stored in your Mac's Keychain, not written into a settings file. When CanvasConnect checks whether the token is still valid, it sends it only to Figma.
- Node.js is downloaded directly from nodejs.org and checked against its published checksums before being used. It's installed into CanvasConnect's own folder, so it doesn't need an administrator password or change anything else on your Mac.

## What you need

- A Mac
- Claude Desktop
- Figma Desktop

## Install

1. Click **CanvasConnect.dmg** above, then the download button.
2. Open it and drag **CanvasConnect** into your **Applications** folder.
3. Open CanvasConnect from **Applications**.

## "CanvasConnect" Not Opened

The first time, macOS says Apple could not verify CanvasConnect. This is expected: the app isn't from the App Store and hasn't been notarised by Apple yet.

1. Click **Done**.
2. Open **System Settings > Privacy & Security** and scroll down.
3. Next to "CanvasConnect was blocked", click **Open Anyway**, then confirm with your password or Touch ID.

After that it opens normally. Always open it from Applications, not from the .dmg window.

## Acknowledgement

CanvasConnect builds on Southleft's open-source Figma Console MCP. Thanks to TJ for making it available to the community and for being so supportive of CanvasConnect being built around it.

Created by Lea Phillips. Not affiliated with Figma, Southleft, Anthropic or OpenAI.
