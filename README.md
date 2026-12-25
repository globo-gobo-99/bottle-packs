# Bottle-Packs

Starter character sprite packs for [**Bottle-Buddy**](https://github.com/globo-gobo-99/bottle-buddy) (`bottle.buddy`) on **Pi Roam** — pre-sliced onto uniform 512×512 transparent RGBA canvases with tuned phosphor `chroma` accents so they render crisply in browser side panes, Ghostty / `rcarmo.webterm` Kitty graphics, and 2×4 Braille / Halfblock terminals.

## Included Starter Packs

- **`volt`** — **Volt** (`chroma: [246, 201, 99]`): High-contrast amber-gold spark companion (`idle`, `blink`, `thinking`, `tools`, `working`, `failed`).
- **`pip`** — **Pip** (`chroma: [117, 186, 180]`): Cool teal desk sprite (`idle`, `blink`, `thinking`, `tools`, `working`, `failed`).
- **`mochi`** — **Mochi** (`chroma: [233, 171, 107]`): Warm peach mascot (`idle`, `blink`, `thinking`, `tools`, `working`, `failed`).

## Install

Copy one or all starter packs into `~/.config/bottle/packs/` (or your `BOTTLE_PACKS_DIR`):

```bash
git clone https://github.com/globo-gobo-99/bottle-packs.git
mkdir -p ~/.config/bottle/packs
cp -r bottle-packs/volt bottle-packs/pip bottle-packs/mochi ~/.config/bottle/packs/
```

Or install a single pack:

```bash
mkdir -p ~/.config/bottle/packs
cp -r volt ~/.config/bottle/packs/
```

Then press **`[k]`** inside `uv run cli/bottle-buddy.py` (or pick the pack in the **+ → Bottle-Buddy** side pane) to cycle through your installed packs.

## Make Your Own Pack

**Bottle-Buddy** ships a zero-config expression-sheet slicer and authoring skill so you can turn any 2×2, 3×2, or 3×3 character sheet into a custom pack in seconds:

- **Slicer CLI:** [`cli/bottle-slice.py`](https://github.com/globo-gobo-99/bottle-buddy/blob/main/cli/bottle-slice.py)
  ```bash
  uv run cli/bottle-slice.py sheet.png --id my-buddy --name "My Buddy" --grid 3x2
  ```
- **Agent Skill:** [`skills/create-bottle-pack/SKILL.md`](https://github.com/globo-gobo-99/bottle-buddy/blob/main/skills/create-bottle-pack/SKILL.md) — prompt template, chroma-key flood-fill slicing, optional outfits (`outfits/<name>/`), and multi-frame animated bits (`bits` + `triggers`).

## License

MIT — see [`LICENSE`](LICENSE).
