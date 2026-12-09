# arithmetic-statistics.org

Source for the collaboration website, published with GitHub Pages.

## Layout

- `index.html` — the whole site, for now. No build step, no dependencies.
- `CNAME` — tells GitHub Pages which custom domain serves this repo.
  Do not delete; removing it unsets the custom domain.
- `.nojekyll` — skips Jekyll processing, since this is plain HTML.

## Editing

Edit `index.html` and push to `main`. GitHub Pages redeploys in a minute or two.
Hard-refresh if you don't see the change (Cmd-Shift-R).

Two spots are marked `EDIT ME`: the description paragraph and the contact
address in the footer.

## Local preview

    python3 -m http.server -d . 8000

then open http://localhost:8000
