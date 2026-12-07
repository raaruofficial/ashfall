# ASHFALL DESCENT — built site (deploy source of record)

Live: https://ashfall.137-184-143-128.sslip.io/ (ore-spare /srv/ashfall, Caddy static)

This repo holds the exact built tree the droplet serves. No build step.
Deploy (on the droplet): git pull, verify `sha256sum index.html` matches the
pinned hash in the ASHFALL report, copy into /srv/ashfall (never --delete on
the server root), chmod dirs 755 / files 644, then curl the live URL and
re-verify the served sha. See ~/workspace/mountain-runner/REPORT_2026-12-06.md
for the ledger entries and the tricks-rework proof.
