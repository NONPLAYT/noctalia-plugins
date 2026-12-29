# noctalia-plugins

My plugins for [Noctalia](https://github.com/noctalia-dev/noctalia).

| Plugin | Description |
| ------ | ----------- |
| [Mihomo Panel](mihomo-panel) | Quick remote for mihomo (Clash Meta): mode, node switching, latency tests, live traffic. |

## Install

```sh
noctalia msg plugins source add nonplayt git https://github.com/NONPLAYT/noctalia-plugins
noctalia msg plugins enable nonplayt/mihomo-panel
```

Or in `config.toml`. Declaring any source replaces the default list, so keep the built-in ones:

```toml
[[plugins.source]]
name = "official"
kind = "git"
location = "https://github.com/noctalia-dev/official-plugins"

[[plugins.source]]
name = "community"
kind = "git"
location = "https://github.com/noctalia-dev/community-plugins"

[[plugins.source]]
name = "nonplayt"
kind = "git"
location = "https://github.com/NONPLAYT/noctalia-plugins"
```

## Development

Each plugin is a top-level directory named after the part of its id after the `/`. `catalog.toml` is rebuilt by CI on
every push to `main`; bump `version` in `plugin.toml` to ship an update.

## License

[MIT](LICENSE)
