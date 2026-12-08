# Does Good Design Have To Be New?

An essay on whether UI/UX designers should prioritize novelty or the familiar patterns that help users reach their goals — built as a single static page.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: essay, pull quotes, conclusion and Sources |
| `styles.css` | All styling and interactions (colors and fonts are CSS variables at the top) |

No JavaScript, no build step, no dependencies — fonts load from Google Fonts.

### How the folding works without JavaScript

Each toggle is a hidden `<input type="checkbox" class="toggle">` plus a `<label for="…">` that points to it.
Clicking the label checks the box, and CSS (`:checked`) shows the matching content:

- citations in the essay open the classmate's original response
- "Read full response" expands a response card
- the Sources pills and group titles open/close the two folded groups

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish with GitHub Pages

1. Create a new repository on GitHub and upload these three files (plus this README) to the root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Editing

- Your name: search for `[YOUR NAME]` in `index.html`.
- Accent color: change `--link` in `styles.css`.
- Classmate responses and quotes live in the Sources section of `index.html`; a card with a `<span class="tag">` is marked as cited/featured.
