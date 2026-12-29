<div align="center">

<img src="assets/icon.svg" width="128" alt="Google TV MCP icon" />

# Google TV MCP

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![npm](https://img.shields.io/npm/v/@kud/mcp-gtv?style=flat-square&color=CB3837)
![Experimental](https://img.shields.io/badge/status-proof%20of%20concept-orange?style=flat-square)
![MIT](https://img.shields.io/badge/licence-MIT-22C55E?style=flat-square)

**MCP server for Google TV — control paired devices (keys, text, app launch) via @kud/gtv.**

<a href="https://kud.io/projects/mcp-gtv">Website</a> · <a href="https://kud.io/projects/mcp-gtv/docs">Documentation</a>

</div>

> **Proof of concept — experimental and unfinished.**
> It isn't on npm yet, so you run it from source. Tool names and behaviour may change at any time: don't rely on it in production.

## Features

- **No credentials** — it reads your paired devices from `~/.config/gtv/config.json`; no API key, no token
- **The whole remote** — navigation, media, volume, power, input
- **Real text input** — type a string straight into the focused field instead of hunting for letters
- **Apps by name** — launch Netflix, YouTube, Prime Video, Spotify and more, or pass a deep-link URI
- **It tells you what happened** — control tools return the TV's power, volume and foreground app, so the model can check its action landed
- **Several TVs** — list the paired devices and switch between them mid-session

![A laptop on the sofa reads "Open YouTube on the TV", and the TV across the room opens YouTube](assets/living-room.jpg)

## Install

You need Node.js 22 or later. Pair your TV once with [`gtv-cli`](https://github.com/kud/gtv-cli) and follow the PIN prompt on the screen:

```sh
npx @kud/gtv-cli pair
```

Then get the server:

```sh
git clone https://github.com/kud/mcp-gtv.git
cd mcp-gtv
npm install
```

## Usage

Once your MCP client is connected, ask for what you want:

```console
> Open YouTube on the TV and turn it up a bit.

gtv_launch_app  app: youtube   →  confirmed
gtv_send_key    key: vol-up    →  sent
  YouTube is open, and the volume is up a notch.
```

It does well at single actions like these. It can't see the screen, so it won't find its way around menus: see [limitations](https://kud.io/projects/mcp-gtv/docs/limitations).

## Configuration

The server speaks stdio, needs no environment variables and works with any MCP-compatible client: Claude Desktop, Cursor, Cline, Zed, Continue and others. Point yours at your clone:

```json
{
  "mcpServers": {
    "mcp-gtv": {
      "command": "npx",
      "args": ["tsx", "/path/to/mcp-gtv/src/index.ts"]
    }
  }
}
```

[Setup](https://kud.io/projects/mcp-gtv/docs/setup) says where that goes in each client, and [Tools](https://kud.io/projects/mcp-gtv/docs/tools) lists every key and app.

<!-- landing:skip -->

## Development

```sh
npm run dev        # run from source with tsx
npm run inspect    # open the MCP Inspector against the source
npm test           # run the unit tests
npm run typecheck  # check the types
npm run build      # compile to dist/ with tsup
```

[`TESTING.md`](TESTING.md) is the manual test plan, which covers every tool against a real TV: run through it before a release. Releases are tag-driven, through GitHub Actions; the first one hasn't happened yet.

The server is a thin layer over [`@kud/gtv`](https://github.com/kud/gtv), which holds the devices, keys and apps and is shared with [`gtv-cli`](https://github.com/kud/gtv-cli), its counterpart in the terminal. Underneath, `@kud/androidtv-remote` handles the pairing and the remote protocol.

<!-- landing:/skip -->

📚 **Full documentation → [mcp-gtv/docs](https://kud.io/projects/mcp-gtv/docs)**
