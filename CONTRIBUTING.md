# Contributing to VanaditeMC

We welcome playtest reports, documentation fixes and code contributions. Please follow
our [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities privately using the
[security policy](SECURITY.md).

## Choose a repository

| Area | Where to start |
| --- | --- |
| Survival, world generation, saving, commands and the WebAssembly plugin API | [Vanadite contributor guide](https://github.com/VanaditeMC/Vanadite/blob/main/CONTRIBUTING.md) |
| Proxy login, forwarding, server switching and fallback | [VanaRelay contributor guide](https://github.com/VanaditeMC/VanaRelay/blob/main/CONTRIBUTING.md) |
| Organization profile, branding and shared community documents | [This repository](https://github.com/VanaditeMC/.github) |

## Report a playtest problem

1. Check the project's compatibility notes and search existing issues.
2. Record the server commit, client version and mods, operating system and any proxy or plugins.
3. Give the shortest steps that reproduce the problem, what you expected and what happened.
   For a world issue, include the generator, seed and coordinates if you can share them.
4. Say whether a reconnect or restart changes the result. Attach only the relevant log
   lines after removing credentials, forwarding secrets and personal information.

For example, if a chest loses items, tell us which player put them in, who could see them,
and what each player saw after rejoining. Use a copy of the world for further testing.

## Submit a change

- Discuss larger changes in an issue before implementation. Keep each pull request focused.
- Follow the repository's build and test instructions. Include a regression test for a fix
  and update the compatibility notes when support changes.
- Describe what you tested with a real client and what you simulated. For performance claims,
  include the hardware, workload, player distribution and a reproducible baseline.
- For profile edits, check the links and both light and dark themes. Keep the public status
  consistent with the projects' compatibility notes.

## Independent implementation

Write original code and submit only work you have permission to contribute under the
repository's license. Use public documentation and observations of behavior. Do not copy
Minecraft code, decompiled sources or code from other server or proxy projects. Keep
official game bundles, generated game data, private worlds and credentials out of commits.
