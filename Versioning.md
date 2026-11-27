> _Generated from the [thetowersdk repository](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main). Edits made here are overwritten on the next push — change the source file instead._

# Versioning


The package follows semantic versioning, and releases are cut automatically from the commit
history — each one is on npm, in [CHANGELOG.md](Changelog) and on the repository's Releases page:

- **Patch** — fixes and data corrections.
- **Minor** — new exports, extractors and data, including data updated for a new game version;
  existing values may change.
- **Major** — breaking API changes. [MIGRATION.md](https://github.com/BeardedUnicorn/TheTowerSDK/blob/main/MIGRATION.md) says what to change in your code
  for each one.

Versions below 1.0.0 were published upstream as `thetowersdk`, where the version was a build
marker rather than a compatibility promise. This fork starts at 1.0.0.

The entry points listed above are the whole public API; there is no path past them.
