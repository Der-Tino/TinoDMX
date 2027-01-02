# TinoDMX – notes for Claude

## Workflow

- Never commit straight to `main`. Work on a branch (`feature/…`, `fix/…`, `docs/…`, `cleanup/…`),
  open a pull request with a short description (what, why, how it was tested), wait for the
  *Build APK* check to pass, then merge the pull request.
- One topic per pull request; a release is its own pull request (`release/x.y.z`) that bumps
  `versionCode`/`versionName` and adds the changelog file.
- Ideas go to Discussions → Feature Requests, device reports to Discussions → Compatibility,
  bugs to Issues.

## Release notes

The release notes come from `fastlane/metadata/android/en-US/changelogs/<versionCode>.txt`
(the workflow puts that file into the GitHub release when `main` gets a new `versionName`).

Every release note – except rc/beta builds – starts with two short lines for users:

```
News-DE: TinoDMX <Version> ist da: <ein kurzer Satz mit dem Haupt-Feature>
News-EN: TinoDMX <Version> is out: <one short sentence with the main feature>
```

- `<Version>` without the leading "v", e.g. `2.8.1`.
- One sentence each, only the main feature – the detailed list follows below.

Example:

```
News-DE: TinoDMX 2.8.0 ist da: Szenen im Edit-Modus bearbeiten, während die Show weiterläuft.
News-EN: TinoDMX 2.8.0 is out: edit scenes in Edit mode while the show keeps running.
- Show: Scenes / Stage and Live / Edit …
```
