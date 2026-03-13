# peek

Interactive screenshot + local LLM analysis wrapper for [Peekaboo](https://github.com/steipete/peekaboo).

![Python](https://img.shields.io/badge/python-3.x-blue)

## What it does

Captures screenshots of running macOS applications via Peekaboo and lets you ask questions about them using a local LLM. Supports interactive app selection with fzf, screenshot history, and a question-answer loop.

## Usage

```bash
peek
```

Select an app (or pick a recent screenshot), then ask questions about what's on screen.

## Install

```bash
# Clone and symlink
git clone https://github.com/mrtysn/peek.git
ln -sf "$(pwd)/peek/peek" ~/.local/bin/peek

# Install Python dependencies
pip install -r requirements.txt
```

## Dependencies

- Python 3
- [rich](https://github.com/Textualize/rich) — terminal formatting
- [Peekaboo](https://github.com/steipete/peekaboo) — screenshot capture + local LLM analysis (must be installed at `~/.local/bin/peekaboo`)
- [fzf](https://github.com/junegunn/fzf) — interactive selection (optional, falls back to numbered menu)

## Configuration

Optional config at `~/.peek/config.json`:

```json
{
  "blocklist": ["AppName"],
  "allowlist": ["AppName"]
}
```

## License

[MIT](LICENSE)
