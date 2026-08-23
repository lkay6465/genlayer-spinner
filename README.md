# GenLayer Spinner — Community Submission

A loading spinner for the GenLayer Portal, built as pure SVG + CSS (no JS, no Lottie runtime).

**Live demo:** _add your deployed URL here after publishing (see "Deploy" below)_

## The idea

GenLayer's Optimistic Democracy consensus works because independent validators
propose and converge on an answer rather than one party deciding alone. The
spinner is a literal, abstract read of that:

- **Three nodes** orbit together but pulse on a staggered beat, like votes
  landing a moment apart instead of in lockstep.
- **The center dot** doesn't move — it's the block being finalized while the
  nodes settle around it.
- **The gradient** (orange → magenta → violet) is the same identity thread
  running through the arc, the nodes, and the center, so it still reads as
  "GenLayer" even at icon size.

## Why it should hold up under review

- **Not a template spinner with a logo slapped on** — the motion itself
  encodes the consensus story; removing the gradient wouldn't fix a generic
  shape underneath it, because there isn't one.
- **Readable at small sizes** — three shapes total (one arc, three dots, one
  center circle), no fine detail, no text.
- **Works on light and dark** — no fixed background fill, gradient contrast
  checked against both.
- **Smooth infinite loop** — pure CSS `@keyframes`, 1.3s rotation with
  staggered pulse offsets, no jump-cut at the loop boundary.
- **Accessible by default** — respects `prefers-reduced-motion`, ships an
  `aria-label` and `<title>`.

## Files

| File | Purpose |
|---|---|
| `genlayer-spinner.svg` | The spinner itself. Drop it in anywhere as an `<img>` or inline it in markup. |
| `index.html` | Live demo page: spinner at 3 sizes on light + dark, code snippet. This is what gets deployed. |
| `LICENSE` | MIT. |

## Usage

```html
<img src="genlayer-spinner.svg" width="32" height="32" alt="Loading">
```

Or inline the `<svg>...</svg>` markup directly in your HTML so the faint
track ring can inherit `currentColor` from its surrounding text color.

## Deploy (to satisfy the "live deployment" requirement)

This is a static site — the fastest path is GitHub Pages:

1. Push this repo to GitHub.
2. Repo **Settings → Pages → Source**: select the `main` branch, root folder.
3. GitHub gives you a URL like `https://<your-username>.github.io/<repo-name>/`.
4. Paste that URL into your Portal submission and into the "Live demo" line
   at the top of this README.

## License

MIT — see `LICENSE`.
