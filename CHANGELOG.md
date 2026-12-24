# Changelog

## [1.1.1](https://github.com/deadnews/gitea-pages/compare/v1.1.0...v1.1.1) - 2026-12-24

### Bug fixes

- don't look for a directory after a failed fetch - ([0b755fd](https://github.com/deadnews/gitea-pages/commit/0b755fd41337aa2adce886a5743349fa923b3ca5))
- don't serve the default branch when the pages branch is missing - ([1b2b678](https://github.com/deadnews/gitea-pages/commit/1b2b6788537a1c29dec5d71371be4c5168d67d6e))

### Chores

- _(git-cliff)_ simplify config - ([73a6d48](https://github.com/deadnews/gitea-pages/commit/73a6d48757d6ec2778cc712c27c300aaccdbe0db))
- _(goreleaser)_ drop the changelog from release notes - ([2fe13fc](https://github.com/deadnews/gitea-pages/commit/2fe13fced80074f056b4e7543aaaa9fab79b0093))
- _(make)_ run `govulncheck` after updating deps - ([a134040](https://github.com/deadnews/gitea-pages/commit/a13404010ce9dc4bd728f6bf16ec3b3626300735))
- set `restart: no` on dev services - ([bcc69b0](https://github.com/deadnews/gitea-pages/commit/bcc69b052b127a8dde77ce5cc60e7c159275a0ea))

## [1.1.0](https://github.com/deadnews/gitea-pages/compare/v1.0.3...v1.1.0) - 2026-11-16

### Features

- send `content-length` with served files - ([ddb0423](https://github.com/deadnews/gitea-pages/commit/ddb0423357713eb526d7a953e2a05a12e75ade50))
- log the stack trace of a recovered panic - ([98a010b](https://github.com/deadnews/gitea-pages/commit/98a010bfb5e0397d5a460841584ade14decefa83))

### Bug fixes

- reject dot segments in owner, repo and file path - ([fc6ad4a](https://github.com/deadnews/gitea-pages/commit/fc6ad4a960b0840f227870818eae0391d9e27f8c))
- redirect to the escaped request path - ([a0ae184](https://github.com/deadnews/gitea-pages/commit/a0ae18434df9f5cec2b63e11839916aec42eb8ec))
- shut down within docker's stop grace period - ([418244e](https://github.com/deadnews/gitea-pages/commit/418244e89cedd9f430627190c6fa97c58aa0d57b))

### Refactor

- replace the gitea sdk with `net/http` - ([3d4d378](https://github.com/deadnews/gitea-pages/commit/3d4d3787c8358dca8a7208ce10998e8aa7d7ae23))
- unexport identifiers in package `main` - ([bb8ca62](https://github.com/deadnews/gitea-pages/commit/bb8ca62cf8e6f8c11d261ad814ccfb1832eb1c63))

### Testing

- build handler requests with `httptest.NewRequestWithContext` - ([edb4ba1](https://github.com/deadnews/gitea-pages/commit/edb4ba10dfe59256fda4597503c859d03acd2560))

### Styling

- break long lines - ([190e706](https://github.com/deadnews/gitea-pages/commit/190e706e3e51a3dc75ea21a52902e21883e67980))

### Chores

- _(make)_ default `tag` to bumped version - ([1d5b635](https://github.com/deadnews/gitea-pages/commit/1d5b635c7db539e2458fc7be65f0a62898ee0565))
- _(prek)_ build `golangci-lint` with a prek-managed go - ([5e459bb](https://github.com/deadnews/gitea-pages/commit/5e459bb22d1cb48db168e1be1f7a7de592b90072))

### Dependencies

- update deps - ([b367e32](https://github.com/deadnews/gitea-pages/commit/b367e328b7541ee72894c9887156993d1d6564e5))

## [1.0.3](https://github.com/deadnews/gitea-pages/compare/v1.0.2...v1.0.3) - 2026-08-22

### Documentation

- _(readme)_ link `compose.dev.yml` - ([8a56d15](https://github.com/deadnews/gitea-pages/commit/8a56d159db2a581ffbe4f9a20f806348c72386b1))

### Chores

- _(docker)_ run as a numeric uid - ([e42ec53](https://github.com/deadnews/gitea-pages/commit/e42ec53ff6e09ff4bde687f3e92b218f89795775))
- _(make)_ add `alpha` target for pre-release tags - ([733895b](https://github.com/deadnews/gitea-pages/commit/733895be810d1206bf3ed3ae56736b2604cd8015))

### Dependencies

- update to `go:1.27` - ([69ef639](https://github.com/deadnews/gitea-pages/commit/69ef639ceecdeb57caaea465e59d3c8bdf023d7d))

## [1.0.2](https://github.com/deadnews/gitea-pages/compare/v1.0.1...v1.0.2) - 2026-07-25

### Bug fixes

- escape path segments to keep the pages branch pinned ([#5](https://github.com/deadnews/gitea-pages/issues/5)) - ([00d9712](https://github.com/deadnews/gitea-pages/commit/00d97127f4ec837c702a1fdc2a4dae93d4d9e004))

### Refactor

- unify startup and shutdown error handling - ([6083cf5](https://github.com/deadnews/gitea-pages/commit/6083cf549b62f4894f6986ca39c1eefd4aaf0969))
- flatten `handlePages` ([#4](https://github.com/deadnews/gitea-pages/issues/4)) - ([1180ddb](https://github.com/deadnews/gitea-pages/commit/1180ddb91b1c193b25736ff3c8a29fc4058f54c2))
- simplify `getFile` error handling - ([fb85374](https://github.com/deadnews/gitea-pages/commit/fb85374fca1cdb9d6d67e35425de8faf26b2fe0c))

### Chores

- _(prek)_ migrate to toml - ([f00f415](https://github.com/deadnews/gitea-pages/commit/f00f4159ce25971723952b287872f011b6de1e67))

## [1.0.1](https://github.com/deadnews/gitea-pages/compare/v1.0.0...v1.0.1) - 2026-05-07

### Bug fixes

- log upstream cause on non-404 fetch failures ([#3](https://github.com/deadnews/gitea-pages/issues/3)) - ([1e2735e](https://github.com/deadnews/gitea-pages/commit/1e2735efc4a08d6a9b27a0ea0119b0f8d834eba6))

### Chores

- _(github)_ replace `codecov` with `coverage-badge-action` - ([82e4957](https://github.com/deadnews/gitea-pages/commit/82e4957fefa4eea308fa402af51f1a56ce215848))

## [1.0.0](https://github.com/deadnews/gitea-pages/commits/v1.0.0) - 2026-03-19

### Features

- init - ([96e4fc3](https://github.com/deadnews/gitea-pages/commit/96e4fc3b6f0a747f76835e1825cf1f061cdd8b93))
