# livesync-bridge-image

Unofficial container builds of [vrtmrz/livesync-bridge](https://github.com/vrtmrz/livesync-bridge),
which publishes no image of its own. The upstream Dockerfile is built unmodified.

A daily workflow builds each new upstream `main` commit once:

- `ghcr.io/fazalaali/livesync-bridge:<YYYYMMDD.HHMMSS>` (upstream commit time, UTC)
- `ghcr.io/fazalaali/livesync-bridge:sha-<commit>`

No `latest` tag. Pin a version.
