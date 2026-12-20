<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-banner-dark.png">
  <img alt="Imperium, the open-source game server panel" src="assets/readme-banner-light.png">
</picture>

<br />

**Imperium** is a free, open-source panel for running game servers. It covers Minecraft, Rust, FiveM, Garry's Mod and more. One command installs it, and everything after that happens in your browser:

```sh
curl -fsSL rcon.sh | sh
```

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

Imperium is in early development. The panel design is close to done, and the daemon is being built now. Watch this page or star the repos to follow along.

| Project | What it is |
| --- | --- |
| **panel** | The web panel, built with Vue 3 and TypeScript |
| **daemon** | `imperiumd`, which runs the game servers on each machine. Written in Rust, based on the AGPL ServerOS daemon |

### License

The panel and daemon are released under AGPL-3.0.
