# README-PUSH — GitHub Pages Site (Paddle KYC Unblock)

## Labels
PROPOSAL_ONLY / NOT_RELEASE_ACCEPTED / NOT_PRODUCTION_CERTIFIED

## Purpose
Push this site to the `ubaid63501.github.io` repo so Paddle can verify the
merchant domain. GitHub Pages auto-provides HTTPS.

## Site contents
- index.html — product page (Invoice Forge Pro v2.2.1, $59 one-time)
- privacy.html — privacy policy
- terms.html — terms of service + refund policy
- contact.html — contact email + mailto form
- about.html — about the developer
- .nojekyll — disables Jekyll processing

## EXACT commands (run in Git Bash / terminal)

### Option A — First push (repo empty or new)

```bash
cd /tmp
rm -rf ubaid63501.github.io
git clone https://github.com/ubaid63501/ubaid63501.github.io.git
cd ubaid63501.github.io
# Copy all site files from the extracted zip into the repo root:
cp -r /path/to/extracted/GITHUB-PAGES-SITE-P20/* .
cp /path/to/extracted/GITHUB-PAGES-SITE-P20/.nojekyll .
git add -A
git commit -m "Add Invoice Forge Pro product site for Paddle verification"
git push origin main
```

### Option B — Repo already has content (update)

```bash
cd /path/to/ubaid63501.github.io
git pull origin main
cp -r /path/to/extracted/GITHUB-PAGES-SITE-P20/* .
cp /path/to/extracted/GITHUB-PAGES-SITE-P20/.nojekyll .
git add -A
git commit -m "Update site for Paddle KYC verification"
git push origin main
```

### Option C — Using GitHub web UI (no git)

1. Go to https://github.com/ubaid63501/ubaid63501.github.io
2. Click "Add file" → "Upload files"
3. Drag all files from this folder (including .nojekyll) into the upload area
4. Commit with message "Add Invoice Forge Pro product site"

## After push

1. Wait 1–2 minutes for GitHub Pages to publish.
2. Visit https://ubaid63501.github.io/ — confirm the product page loads over HTTPS.
3. Verify all links (Home, About, Contact, Privacy, Terms) return 200.
4. Confirm the Paddle checkout button links to:
   https://buy.paddle.com/product/pri_01mapej70qdpns9nmej0ydqk1x
5. In Paddle dashboard, re-submit the domain for review.

## Notes
- .nojekyll is required to prevent Jekyll from processing files.
- Do not add any login wall, bot protection, or "coming soon" page.
- Contact email in files is ubaid63501@gmail.com — replace if different.
- Paddle API key is stored separately in project .env — never commit it.