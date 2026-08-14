# clinic-management-updates

Release artifacts and the auto-update feed for **ClinicManager** (Windows, Linux, Android).

This repo holds no application source. The source lives in
[`clinic-management`](https://github.com/mayurthete4/clinic-management); this one exists purely
so installed copies have a stable, public place to check for updates and download from. It is
the ClinicManager counterpart of `medisuite-updates`.

## What is served from here

GitHub Pages publishes the `docs/` folder of `main` at
`https://mayurthete4.github.io/clinic-management-updates/`:

| URL | Purpose |
| --- | --- |
| [`/update.json`](https://mayurthete4.github.io/clinic-management-updates/update.json) | The update feed every install polls. Matches `CLINICMANAGER_UPDATE_FEED_URL`'s default in `app.py`. |
| [`/privacy-policy.html`](https://mayurthete4.github.io/clinic-management-updates/privacy-policy.html) | Public privacy policy. Google Play requires a reachable URL for this (see `docs/PLAY_DATA_SAFETY.md` in the source repo). |

Binaries (`.deb`, `.exe`, `.apk`) are attached to **GitHub Releases** on this repo, not committed
to it. `docs/update.json` points at `releases/latest/download/<stable-filename>`, so the download
URLs never change from release to release.

## Publishing a release

The `release.yml` workflow in the source repo builds all three platforms and uploads them here.
Full procedure, including the stable filenames to use: `packaging/update/RELEASE_CHECKLIST.md`
in the source repo.

Bump `docs/update.json` **last** — an install offers an update the moment `latest_version`
exceeds what it is running, so raising it before the binaries are attached sends every device
to a download that 404s.

## Current state

Seeded, with **no releases published yet**. `docs/update.json` is carried over from the source
repo at `latest_version` 1.8.0, deliberately left below the current app version so that no
install is offered an update that has nothing behind it. The first real release should set it to
that release's version.
