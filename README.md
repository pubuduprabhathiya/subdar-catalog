# subdar-catalog

GitHub Pages host for the Subdar app's price catalog.

The one published file is `catalog-v1.json.gz` (a gzipped envelope with an Ed25519 signature inside), served at:

https://pubuduprabhathiya.github.io/subdar-catalog/catalog-v1.json.gz

Phones read only that URL and never follow redirects, so don't add a custom domain to this Pages site.

Files are produced by `tool/release/publish_catalog.sh` in the app repo. Never commit a private key here.
