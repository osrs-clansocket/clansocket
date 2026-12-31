# clansocket

This workspace fetches the public repositories of [ClanSocket](https://clansocket.com) with one command.

```sh
git clone --recurse-submodules https://github.com/osrs-clansocket/clansocket
```

| Folder | Holds |
|---|---|
| `clansocket.relay` | the server and the website |
| `clansocket.watchdog` | the program that records the relay's uptime |
| `clansocket.discord` | the command line that manages the Discord server |
| `clansocket.deploy` | the templates for a server |
| `clansocket.brand` | the logo, the badge and the icon |
| `clansocket-plugin` | the RuneLite plugin |
| `clansocket-plugin.wiki` | the guide for players, clans and sites |

Each folder is a repository of its own. GitHub shows it as a link, and the command above fills it with its files. The README inside names the tools and the commands that build it.

A clone made without `--recurse-submodules` has empty folders. This command fills them.

```sh
git submodule update --init --recursive
```

## Contribute

Open an issue or a pull request in the repository the change belongs to. Its CONTRIBUTING.md names the steps. [SECURITY.md](SECURITY.md) says how to report a weakness in private.

## Licence

BSD-2-Clause, in [LICENSE](LICENSE). Each repository holds its own licence file.
