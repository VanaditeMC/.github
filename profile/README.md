<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VanaditeMC/.github/main/profile/assets/vanaditemc-logo-on-dark.svg">
    <img alt="VanaditeMC" src="https://raw.githubusercontent.com/VanaditeMC/.github/main/profile/assets/vanaditemc-logo.svg" width="370">
  </picture>
</p>

<p align="center">
  <strong>A Minecraft: Java Edition server and proxy built from scratch in Rust</strong><br>
  <a href="https://github.com/VanaditeMC/Vanadite">Server</a> ·
  <a href="https://github.com/VanaditeMC/VanaRelay">Proxy</a> ·
  <a href="https://github.com/VanaditeMC/Vanadite/blob/main/docs/plugins.md">Plugin guide</a> ·
  <a href="https://github.com/VanaditeMC/Vanadite/blob/main/ROADMAP.md">Roadmap</a>
</p>

## From a single server to a network

Run **Vanadite** on its own, build custom game mechanics with WebAssembly plugins,
or connect multiple servers through **VanaRelay**. Both run as native executables
on **Linux** and **Windows**. Java is only needed when building from source.

**Pre-alpha** · Minecraft: Java Edition 26.4 · Protocol 778

| Project | What it does | Test coverage |
| :--- | :--- | :--- |
| **[Vanadite](https://github.com/VanaditeMC/Vanadite)** | Generates and saves worlds, processes player activity in parallel across regions and hosts plugins. | [Gameplay, world saves and client support](https://github.com/VanaditeMC/Vanadite/blob/main/COMPATIBILITY.md) |
| **[VanaRelay](https://github.com/VanaditeMC/VanaRelay)** | Authenticates players, routes connections and handles transfers between servers. | [Login, switching and fallback](https://github.com/VanaditeMC/VanaRelay/blob/main/COMPATIBILITY.md) |

## Try it out

**Run a server.** [Build Vanadite](https://github.com/VanaditeMC/Vanadite#building-from-source)
and start it in a fresh directory. Use a test world while the save format is evolving.
If you [report a problem](https://github.com/VanaditeMC/Vanadite/issues/new/choose),
include the build, client version and steps to reproduce it.

**Write a plugin.** Start with a welcome message or a custom command. The
[plugin interface](https://github.com/VanaditeMC/Vanadite/blob/main/wit/plugin.wit)
lists the events and actions available today. Vanadite loads WebAssembly components
(`.wasm`). Bukkit and Paper plugins (`.jar`) cannot be loaded directly.

**Test a network.** Follow the [forwarding guide](https://github.com/VanaditeMC/VanaRelay/blob/main/docs/forwarding.md)
to connect VanaRelay to two private backends. Try switching servers and disconnecting
one backend while a player is online.

---

[Contributing](https://github.com/VanaditeMC/.github/blob/main/CONTRIBUTING.md) ·
[Code of conduct](https://github.com/VanaditeMC/.github/blob/main/CODE_OF_CONDUCT.md) ·
[Report a security issue privately](https://github.com/VanaditeMC/.github/blob/main/SECURITY.md)

<sub>VanaditeMC is an independent project. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.</sub>
