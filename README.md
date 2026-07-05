# League Hub — legal

Public privacy policy for the League Hub mobile app.

## Live URL

**https://jesusd3826.github.io/league-hub/privacy-policy.html**

## GitHub Pages setup (use this — no Actions required)

1. Open **Settings → Pages**: https://github.com/jesusd3826/league-hub/settings/pages
2. **Build and deployment → Source:** **Deploy from a branch** (not GitHub Actions)
3. **Branch:** `main` · **Folder:** `/docs`
4. Click **Save**
5. Wait 2–5 minutes, then open the live URL above

You should see a green “Your site is live at …” banner on that settings page.

### If you previously used GitHub Actions

- Switch the source to **Deploy from a branch** as above
- Ignore failed **Deploy privacy policy** workflow runs (workflow removed from this repo)
- Do **not** re-run old failed deploy jobs — change the source and save

### Troubleshooting

| Problem | Fix |
|---------|-----|
| 404 after push | Confirm Pages source is **main** + **/docs**, not `/ (root)` |
| Wrong URL | Use `/privacy-policy.html`, not `/docs/privacy-policy.html` |
| Still 404 after 10 min | Settings → Pages → confirm the green live URL banner appears |

Policy HTML is copied from the private app repo via `npm run pages:publish` in `mens-basketball-league`.
