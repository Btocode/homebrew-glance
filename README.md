# Homebrew tap for Glance

[Glance](https://github.com/Btocode/glance) is a writing assistant for your whole desktop.

```sh
brew install btocode/glance/glance
glance setup        # per-user setup: login agent, grammar engine, checks
```

macOS asks once for Accessibility for Glance's Python. `glance setup --undo` and
`brew uninstall glance` remove it again.
