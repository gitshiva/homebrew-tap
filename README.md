# Homebrew Tap

Homebrew formulae and casks for macOS projects by [@gitshiva](https://github.com/gitshiva).

## Memory Pressure Gadget

Install the menu bar app and bundled CLI:

```sh
brew install --cask gitshiva/tap/memory-pressure-gadget
```

The current app is not Developer ID-signed or notarized, so macOS may report it as damaged on first launch. If you trust the release, remove the quarantine attribute and open it:

```sh
xattr -dr com.apple.quarantine /Applications/MemoryPressureGadget.app
open /Applications/MemoryPressureGadget.app
```

This bypasses Gatekeeper's quarantine check for this app. If you installed it somewhere other than `/Applications`, use that path instead.

Install only the CLI:

```sh
brew install gitshiva/tap/memory-pressure-gadget
```

The cask and formula download release artifacts from the [Memory Pressure Gadget](https://github.com/gitshiva/memory-pressure-gadget) repository. Both currently require macOS Tahoe (26) or newer.
