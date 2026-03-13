# mermaid-view

Open Mermaid diagrams from your clipboard directly in [mermaid.live/view](https://mermaid.live/view) -- no editor UI, just the rendered diagram.

Built for launcher menus (rofi, wofi, dmenu) so you can go from code to diagram in two steps: copy, launch.

## Requirements

- `python3` (uses only stdlib: `json`, `zlib`, `base64`)
- `xclip` (X11) or `wl-clipboard` (Wayland)
- `notify-send` (libnotify) for error notifications
- `xdg-open` or any browser

## Install

```bash
# Copy the script
cp mermaid-view ~/.local/bin/
chmod +x ~/.local/bin/mermaid-view

# Copy the desktop entry (for rofi/app launchers)
cp mermaid-view.desktop ~/.local/share/applications/
```

## Usage

1. Copy a Mermaid diagram to your clipboard
2. Run `mermaid-view` from your terminal or app launcher

The diagram opens in your default browser as a fullscreen rendered view on mermaid.live.

Everything runs locally -- your diagram code is encoded client-side in the URL fragment and never sent to any server.

## How it works

The script reads your clipboard, wraps the Mermaid code in the same JSON state format that mermaid.live uses, compresses it with zlib (pako-compatible), base64url-encodes it, and opens the resulting `mermaid.live/view#pako:...` URL in your browser.
