# release-and-publishing

## What it is
Shipping the plugin to pub.dev: the version, the changelog, what reaches the archive, and the workflow that publishes it.

## Governing decisions
**None** as a decision record. Automated publishing behind an approved GitHub environment is the maintainer's call (2026-12-10).

## Design model
- **Publishing is a tag push, approved in GitHub.** Pushing a `v<version>` tag runs `.github/workflows/publish.yml`, which waits for approval in the GitHub environment `pub.dev` and then runs `flutter pub publish --force` with the OIDC token `dart-lang/setup-dart` fetches, on Flutter stable. pub.dev accepts the upload only because its admin page names this repository, the tag pattern `v{{version}}` and that environment, and only when `pubspec.yaml`'s `version` equals the tag's (dart.dev "Automated publishing", read 2026-12-10). The tag push asks for a publish; approving the run is the publish.
- `.pubignore` keeps `docs/`, `CLAUDE.md` and `AGENTS.md` out of the published archive. Pub reads `.pubignore` **in place of** the root `.gitignore`, so every root `.gitignore` entry is repeated in it; an entry added to one and not the other ships, or stops shipping, without anyone seeing it. The `.gitignore` files under `example/`, `android/` and `ios/` still apply, since a `.pubignore` replaces only the `.gitignore` in its own directory.
- 0.1.0 was published by hand and has no git tag; the first tag will be the first automated release.

## Code
- `pubspec.yaml` — `version`, `environment`
- `CHANGELOG.md`, `README.md`, `LICENSE`, `.pubignore`
- `.github/workflows/publish.yml`

## Reference behaviour
**None.**

## Cross-cutting invariants
**None** yet.

## Blast radius
- A file `.pubignore` misses ships for good: pub.dev keeps every version.
- The tag pattern, the environment name and the repository live both here and on pub.dev's admin page; changing one side alone makes pub.dev reject the publish.

## Known holes / open
- No CI runs on this repository, so nothing checks a release before its tag is pushed.
