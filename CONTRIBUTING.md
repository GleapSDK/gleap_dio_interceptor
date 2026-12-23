# Contributing

## Releasing

GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)) publishes to [pub.dev](https://pub.dev/packages/gleap_dio_interceptor) when a version tag is pushed. Nobody runs `flutter pub publish` by hand.

1. In a PR, set `version` in `pubspec.yaml` and add a `## X.Y.Z` section at the top of `CHANGELOG.md`. pub.dev shows it, and it becomes the GitHub release notes.
2. Merge the PR into `main`.
3. Tag the merge commit and push the tag: `git tag X.Y.Z && git push origin X.Y.Z`. The tag is the plain version, no `v`.

One-time setup on pub.dev → `gleap_dio_interceptor` → Admin → Automated publishing: enable publishing from GitHub Actions (push events), repository `GleapSDK/gleap_dio_interceptor`, tag pattern `{{version}}`, no GitHub Actions environment.
