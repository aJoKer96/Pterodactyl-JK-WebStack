# Webstack 0.1.1 – Security rebuilds

The image is rebuilt on pushes to `main`, manual workflow dispatch and daily at 03:23 UTC (GitHub may delay or disable scheduled runs after inactivity). Each build pulls the current Debian 13 base, disables the layer cache, refreshes APT packages, and checks the installed PHP 8.4 packages against the minimum fixed Debian version for DSA-6641-1 (`8.4.28-1~deb13u1`). This is a baseline, not a full CVE scan.

A temporary isolated CI container checks Apache/PHP, rewrite, phpMyAdmin HTTP reachability and an authenticated database query before publication. No deployment to Wings is automatic.

## Image tags

- `0.1.0`: intentionally updated compatibility alias for the existing Pterodactyl Egg.
- `0.1.1`, `php8.4`, `latest`: rolling aliases for the same tested image.
- `build-<run-id>-<attempt>`: unique build tag; use the digest or this tag for a specific build. Keep old tags/digests for diagnosis and rollback; database downgrades may require restoring a backup.

This supersedes the immutable-version-tag suggestion in the older README for these rolling tags.

## Deploy an update

1. Wait for the GitHub Actions workflow to succeed. Verify that the intended image/tag was pushed.
2. Stop the Webstack cleanly; create a verified backup of the persistent `/home/container` data (including database, website and credentials). Do not share database credentials.
3. On the Wings host: `docker pull ghcr.io/ajoker96/pterodactyl-webstack:0.1.0`.
4. Use Pterodactyl Reinstall and then Start. The existing repository Egg installer creates directories and only writes example files if missing; check that the imported Egg matches this version. No Egg import or change to its existing 0.1.0 tag is needed. Reinstall is not a backup mechanism.
5. On the Wings host, compare the running container's `.Image` (`docker inspect -f '{{.Image}}' <container>`) with `docker image inspect -f '{{.Id}}' ghcr.io/ajoker96/pterodactyl-webstack:0.1.0`; they must match. Check `docker exec <container> php -v` and `docker exec <container> dpkg-query -W php8.4-cli php8.4-common libapache2-mod-php8.4` and verify website/database functionality.

## Remaining security limitation (2026-11-26)

phpMyAdmin remains pinned to the official 5.2.3 release and the existing SHA256. This release has a reported WebAuthn second-factor bypass (CVE-2026-119561). Do not expose phpMyAdmin publicly; use a protected management network/VPN and revisit the pin when an official fixed release is available. This update does not claim to fix that CVE or every other vulnerability. The existing app, startup, Egg and storage layout are unchanged.

References:
- https://security-tracker.debian.org/tracker/DSA-6641-1
- https://www.phpmyadmin.net/downloads/
- https://github.com/advisories/GHSA-hmm7-jqq6-vwhr
