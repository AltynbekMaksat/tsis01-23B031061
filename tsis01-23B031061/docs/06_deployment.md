# Deployment and launch

## Hosting platforms (all must use HTTPS)
InfinityFree (free hosting + free subdomain). Bolt.new for development. GitHub for the repository. Google Fonts (CSS over HTTPS).

## Public URL
TODO: https://<your-subdomain>.freedev.app (fill after deployment)

## Release tag
v1.0 (to be created: `git tag v1.0 && git push origin v1.0`)

## Launch date
TODO

## Screenshots
Local-build screenshots in docs/evidence/ (desktop_*.png, mobile_*.png). TODO: add screenshots of the hosted site.

## Checks on hosted site
NOT DONE yet (T-13). Upload the contents of `src/` (not the folder) into `htdocs`, delete the default index2.html, enable the free SSL certificate, then test kk/ru/en on desktop and mobile.

## Hosting limitations
InfinityFree file-size limit (photos were compressed for this); free hosting may be slow or temporarily unreachable.
