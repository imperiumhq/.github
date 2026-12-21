<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-banner-dark.png">
  <img alt="Imperium, the open-source game server panel" src="assets/readme-banner-light.png">
</picture>

<br />

**Imperium** is a free, open-source panel for running game servers. It covers Minecraft, Rust, FiveM, Garry's Mod, ARK, Palworld, Valheim and more. The goal is one command to install it, with everything after that happening in your browser:

```sh
curl -fsSL https://rcon.sh | sh
```

The installer isn't out yet. See the status below.

Find out more at [imperiumpanel.com](https://imperiumpanel.com).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/panel-dark.webp">
  <img alt="The Imperium panel showing a Minecraft server's overview" src="assets/panel-light.webp">
</picture>

### Why another panel

- **Set up in minutes.** A guided setup in the browser replaces the config files and long install guides.
- **The add-ons people pay for, built in.**
  - Modrinth and Hangar installs
  - version switching
  - player management
  - free subdomains
  - backups to S3 or B2
  - light and dark themes
- **A console on every page.** The live log and a command line follow you around the panel.
- **Moving over is easy.** A guided import brings users, servers and templates over from Pterodactyl or Pelican.
- **Make it yours.** Layouts, sidebars, themes and transitions are all yours to change, without forking anything.

### Status

Imperium is in alpha and not ready for production. The panel is designed and being wired to the API page by page, the API is built, and the daemon runs game servers through its own game API. The installer and a first alpha release come next. The [roadmap](https://github.com/imperiumhq/panel/blob/main/ROADMAP.md) has the details.

| Repository | What it is |
| --- | --- |
| [panel](https://github.com/imperiumhq/panel) | The web panel, built with Vue 3 and TypeScript |
| [api](https://github.com/imperiumhq/api) | The backend: accounts, permissions, nodes and servers. Bun, Hono and Postgres |
| [daemon](https://github.com/imperiumhq/daemon) | `imperiumd`, which runs the game servers on each machine. Written in Rust, based on the AGPL ServerOS daemon |
| [docs](https://github.com/imperiumhq/docs) | The documentation at [imperiumpanel.com/docs](https://imperiumpanel.com/docs) |

### Get involved

- Chat with us on [Discord](https://discord.gg/gamepanel).
- Read the [contributing guide](https://github.com/imperiumhq/panel/blob/main/CONTRIBUTING.md) and pick something from the [good first issues](https://github.com/imperiumhq/panel/blob/main/ROADMAP.md#good-first-issues).
- Report security problems privately. See our [security policy](https://github.com/imperiumhq/.github/blob/main/SECURITY.md).

### License

The panel, API and daemon are released under AGPL-3.0. The Enterprise features in the API's `ee/` folder are source-available under their own license.
