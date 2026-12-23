# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [4.0.9] - 2026-12-23

### Changed

- Base image updated to `bfren/node` [6.0.8](https://github.com/bfren/docker-node/blob/v6.0.8/CHANGELOG.md), which
  includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.

### Security

- The hourly clean-up of expired files runs as `node` instead of root
  ([docker-alpine-s6#228](https://github.com/bfren/docker-alpine-s6/issues/228)).

## [4.0.8] - 2026-12-21

### Changed

- Base image updated to `bfren/node` [6.0.7](https://github.com/bfren/docker-node/blob/v6.0.7/CHANGELOG.md), which
  moves from Alpine 3.24 to 3.25, npm 11 to 12, and Nushell 0.117 to 0.118.0 - your own Nushell scripts may need
  changes.

### Fixed

- Send updated from 3.5.1 to [3.5.2](https://github.com/timvisee/send/compare/v3.5.1...v3.5.2), which keeps trying to
  reconnect to Redis after a long outage, so the container no longer needs restarting. An upload whose details can't be
  saved to Redis now fails, instead of leaving a file that can't be downloaded.

### Security

- Node.js updated from 26.13.1 to [26.15.1](https://github.com/nodejs/node/releases/tag/v26.15.1), which includes the
  security fixes in [26.15.0](https://github.com/nodejs/node/releases/tag/v26.15.0) that 4.0.7 could not include.

## [4.0.7] - 2026-12-16

### Security

- Base image updated to `bfren/node` [6.0.6](https://github.com/bfren/docker-node/blob/v6.0.6/CHANGELOG.md), which
  fixes a use-after-free in BusyBox `awk` (CVE-2026-38753). Node.js stays on 26.13.1 - when this version was released,
  Alpine had not yet packaged 26.15.0, which fixes several Node.js vulnerabilities.

## [4.0.6] - 2026-12-06

### Changed

- Base image updated to `bfren/node` [6.0.5](https://github.com/bfren/docker-node/blob/v6.0.5/CHANGELOG.md), which
  moves to `bfren/alpine-s6` 7.1.0.

## [4.0.5] - 2026-12-03

### Changed

- Base image updated to `bfren/node` [6.0.4](https://github.com/bfren/docker-node/blob/v6.0.4/CHANGELOG.md), which
  moves to `bfren/alpine-s6` 7.0.4.

## [4.0.4] - 2026-11-25

### Changed

- Base image updated to `bfren/node` 6.0.3, which updates Node.js 26 to 26.13.1 and moves to `bfren/alpine-s6`
  7.0.3 - see the [Node.js changelog](https://github.com/bfren/docker-node/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps. It says the proxy starts with Let's Encrypt staging certificates, and
  adds the Redis volume that uploads need to survive a restart.
- `docker-compose.yml` now matches the README Quickstart, which starts on Let's Encrypt's staging server. The README now
  uses `.env.sample` too, so the Send domain is set in one place.

## [4.0.3] - 2026-11-20

### Changed

- Send updated to 3.5.1.

## [4.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/node` 6.0.2, which moves to `bfren/alpine-s6` 7.0.2 and Nushell 0.117.0 - see the
  [Node.js changelog](https://github.com/bfren/docker-node/blob/main/CHANGELOG.md).

## [4.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/node` 6.0.1, which moves to Alpine 3.24.4 (with security fixes) and rebuilds BusyBox,
  figlet and Nushell - see the
  [Node.js changelog](https://github.com/bfren/docker-node/blob/main/CHANGELOG.md).

## [4.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/node` 6.0.0 - see the
  [Node.js changelog](https://github.com/bfren/docker-node/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Send updated to 3.5.0.
- Built on Node.js 26 instead of Node.js 24.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

[4.0.9]: https://github.com/bfren/docker-send/compare/v4.0.8...v4.0.9
[4.0.8]: https://github.com/bfren/docker-send/compare/v4.0.7...v4.0.8
[4.0.7]: https://github.com/bfren/docker-send/compare/v4.0.6...v4.0.7
[4.0.6]: https://github.com/bfren/docker-send/compare/v4.0.5...v4.0.6
[4.0.5]: https://github.com/bfren/docker-send/compare/v4.0.4...v4.0.5
[4.0.4]: https://github.com/bfren/docker-send/compare/v4.0.3...v4.0.4
[4.0.3]: https://github.com/bfren/docker-send/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/bfren/docker-send/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/bfren/docker-send/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/bfren/docker-send/compare/v3.1.3...v4.0.0
