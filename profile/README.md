# STARTER Project

First public release: **0.1.0**

Free-software Autotools packages for a local controller and its peers.
Site, manuals, and release tarballs live on the project pages — this org
holds the source trees and GitHub Releases.

**[Download](https://www.starter-project.org/en/download/)** ·
**[Documentation](https://www.starter-project.org/en/documentation/)** ·
**[Discussions](https://github.com/orgs/starterproject/discussions)** ·
**[Site](https://www.starter-project.org/)**

Prefer the `.tar.xz` archives for `./configure && make` — they already
include generated Autotools files. Tag **`0.1.0`** on each repo matches
those tarballs.

## Packages

### Core

| Package | Role |
|---------|------|
| [starter-core](https://github.com/starterproject/starter-core) | Controller: rules, I/O, peers, history |
| [starter-debugger](https://github.com/starterproject/starter-debugger) | CLI for the core debug interface |

### Peers

| Package | Role |
|---------|------|
| [starter-configurable-service](https://github.com/starterproject/starter-configurable-service) | STCS — XML-driven I/O bridge |
| [starter-configurable-adapter](https://github.com/starterproject/starter-configurable-adapter) | STCA — adapter + plugin API |
| [starter-addons](https://github.com/starterproject/starter-addons) | Helpers and tools |

### STCA plugins

| Package | Role |
|---------|------|
| [stca-plugin-ariston-remotethermo](https://github.com/starterproject/stca-plugin-ariston-remotethermo) | Ariston Net / Remotethermo |
| [stca-plugin-parameters](https://github.com/starterproject/stca-plugin-parameters) | Persistent numeric parameters |
| [stca-plugin-tuya-cloud](https://github.com/starterproject/stca-plugin-tuya-cloud) | Tuya Cloud OpenAPI |

### Bridges

| Package | Role |
|---------|------|
| [starter-http-bridge](https://github.com/starterproject/starter-http-bridge) | Peer I/O over STServer + JSON REST |
| [starter-mqtt-bridge](https://github.com/starterproject/starter-mqtt-bridge) | Peer I/O over MQTT/MQTTS |

## Build order (minimal stack)

**core → debugger → STCS → STCA → addons**, then plugins and bridges as needed.

Step-by-step: [Install from source](https://www.starter-project.org/en/tutorials/install-from-source/)

## License

**GPL-3+** for programs, **LGPL-3+** for public libraries  
(see each tree’s `COPYING` / `COPYING.LESSER`).
