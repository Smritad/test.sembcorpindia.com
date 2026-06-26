# test.sembcorpindia.com

Static export of a Next.js site. The ready-to-host website files are in the [`out/`](out/) folder.

## Deploying to cPanel (subdomain)

This is a static site — no build step, no Node.js needed. Just upload the files.

1. In cPanel, find the **Document Root** of your subdomain (e.g. `test.sembcorpindia.com`).
2. Upload **the contents of the [`out/`](out/) folder** (not the `out` folder itself) into that document root.
3. `index.html` must sit **directly** in the document root.
4. Visit `http://test.sembcorpindia.com`.

### Using cPanel Git Version Control (optional)
If you pull this repo directly via cPanel's **Git Version Control**, remember the
website files live in the `out/` subfolder, so point the subdomain's document
root at `.../repo/out` (or copy `out/`'s contents into the document root after pulling).
