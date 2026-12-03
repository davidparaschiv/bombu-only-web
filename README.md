# Bombu DJ website

Static product website for https://bombu-dj.com/. Preview locally with `python3 -m http.server 8080`.

## Publish

After creating the repository, commit the site and configure GitHub Pages to publish `gh-pages` from its root. Set the custom domain to `bombu-dj.com`, configure DNS, and enable HTTPS. Run `./deploy.sh` from the committed checkout. It checks the source and published files before pushing the Pages branch.

Run `python3 scripts/check_indexing.py --live` after publication to check response headers, redirects and canonical URLs. Submit `https://bombu-dj.com/sitemap.xml` in the Bombu DJ Search Console property.

## Checkout and download

The form uses the Bombu backend in `site-config.js`. Before launch, allow `https://bombu-dj.com` in that backend and update its Stripe checkout return URLs from the old embedded page to the new site. Check the existing customer portal's return URL as well.

The download still points to the existing `Bombu.dmg` asset in the SHIFT Beat GitHub release. Update the download URL in `site-config.js` and `index.html` together if the installer moves to the Bombu DJ repository.
