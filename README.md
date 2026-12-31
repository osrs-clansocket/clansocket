# clansocket

This workspace fetches the public repositories of [ClanSocket](https://clansocket.com) with one command.

```sh
git clone --recurse-submodules https://github.com/osrs-clansocket/clansocket
```

| Folder | Holds |
|---|---|
| `clansocket.relay` | the server and the website |
| `clansocket-plugin` | the RuneLite plugin |

Each folder is a repository of its own, and its README names the tools and the commands that build it.

## Update

```sh
git pull --recurse-submodules
git submodule update --init --recursive
```

## Contribute

Open an issue or a pull request in the repository the change belongs to.

## Licence

BSD-2-Clause, in [LICENSE](LICENSE). Each repository holds its own licence file.
