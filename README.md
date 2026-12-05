# Tell-Tail for Codex

This catalog installs Tell-Tail on an Apple Silicon Mac and makes it available in local Codex chats. The plugin includes the executable. For standalone use, see the [Homebrew and Cargo instructions](https://tell-tail.dev/#install).

## Use in Codex

On your first visit, choose **Copy catalog**, then **Use in Codex** on the [Tell-Tail website](https://tell-tail.dev/#use-in-codex). In Plugins, choose **Add → Add a marketplace**, paste `zuchka/tell-tail-plugins`, and select **Add marketplace**. Codex opens the Tell-Tail catalog. Select **Tell-Tail → Install**. Once the catalog is added, **Use in Codex** opens the listing directly.

In a local Codex chat, open the side-panel tab picker and choose **Tell-Tail**. With tracing enabled, the panel opens to tool results from that chat and refreshes as new ones arrive. Turn on **All desktop activity** to see results from other local chats. Switch it off to return to this chat. If the panel shows **Upgrade needed**, ask Tell-Tail to upgrade the local collector. Restarting the collector clears its in-memory history. If the panel is offline, ask **“Check Tell-Tail capture health.”**

To open the full dashboard with session logs, ask **“Open my Codex logs.”**

For ongoing tool-call tracing, ask **“Set up persistent tool-call tracing.”** After you approve setup, restart Codex once. The collector then starts at login. If you enable the collector, ask Codex to uninstall it before removing the plugin.

### Install with the Codex CLI

```sh
codex plugin marketplace add zuchka/tell-tail-plugins
codex plugin add tell-tail@tell-tail-plugins
```

## Package

Plugin 0.6.0 bundles the Tell-Tail 0.6.0 executable built with the desktop-panel feature for macOS arm64. The [build record](plugins/tell-tail/build.json) identifies the [source commit](https://github.com/zuchka/tell-tail/tree/5a98b7112c5c745c0b68d639be423fadc91ee3e4) and executable checksum.

[Privacy policy](https://tell-tail.dev/privacy) · [Report an issue](https://github.com/zuchka/tell-tail/issues) · [License](plugins/tell-tail/LICENSE)
