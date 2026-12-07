# Auto Release Template

[![version][version-img]][version-href]
![prs-welcome][prs-welcome-img]

Automates versioning, changelog generation, and GitHub Release creation while keeping release preparation and publication under your control.

Package publishing is optional and documented separately in the [Wiki][wiki-link].

## How It Works

1. Commit your changes following the [Conventional Commits][conventional-commits-link] convention.
1. Run `npm run release`. It bumps the version, updates `CHANGELOG.md`, creates a release commit, and adds a Git tag locally.
1. Review the generated changes and push when ready: `git push --follow-tags`.
1. The GitHub Action detects the pushed tag and creates a GitHub Release with the corresponding changelog section.

To preview the release without modifying files or creating Git objects, run `npm run release -- --dry-run`.

## Components

- [absolute-version/commit-and-tag-version][commit-and-tag-version-link] – bumps version, updates `CHANGELOG.md`, creates a commit and a Git tag.
- [yashanand1910/standard-release-notes][standard-release-notes-link] – extracts the release notes for the current version from `CHANGELOG.md`.
- [softprops/action-gh-release][action-gh-release-link] – creates GitHub Releases from pushed tags.

## Customization

To customize commit message formatting, tag prefix, or which commits appear in the changelog, edit the [.versionrc.cjs](.versionrc.cjs) file.

For the full list of supported options, check the [Conventional Changelog Config Spec][conventional-changelog-spec-link].

<!-- Badges -->
[version-img]: https://img.shields.io/github/tag/VChet/auto-release-template?label=version&style=flat-square
[version-href]: https://github.com/VChet/auto-release-template/releases
[prs-welcome-img]: https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square
<!-- Links -->
[conventional-commits-link]: https://www.conventionalcommits.org/en/v1.0.0
[commit-and-tag-version-link]: https://github.com/absolute-version/commit-and-tag-version
[standard-release-notes-link]: https://github.com/yashanand1910/standard-release-notes
[action-gh-release-link]: https://github.com/softprops/action-gh-release
[conventional-changelog-spec-link]: https://github.com/conventional-changelog/conventional-changelog-config-spec/blob/master/versions/2.2.0/README.md
<!-- Wiki -->
[wiki-link]: https://github.com/VChet/auto-release-template/wiki
