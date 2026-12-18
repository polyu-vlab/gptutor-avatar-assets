# gptutor-avatar-assets

Source archives for the 3D people (Rocketbox avatars and the faces, textures and masks derived from them) that
GPTutor's simulations use. The files themselves live only as **release attachments**; git holds just this README,
`AGENTS.md`, `CLAUDE.md` and the Rocketbox licence (`ROCKETBOX-LICENSE.txt`).

The GPTutor backend (`polyu-vlab/gptutor-backend`) downloads a release, checks every file against the manifest
committed in the backend, and publishes the files to the public asset store
`https://gptutors3.comp.polyu.edu.hk/gptutor-resources/rocketbox/<version>/`. Nobody uploads to the store by hand.

## Naming

One release per bundle version:

| Item | Value | Example |
| --- | --- | --- |
| Bundle | the key in `BUNDLES` in the backend's `scripts/publish-rocketbox-assets.mjs` | `rocketbox-seniors` |
| Version | that bundle's `version` in `BUNDLES` | `2026-12-11.1` |
| Tag and release title | `<bundle>-<version>` | `rocketbox-seniors-2026-12-11.1` |
| Single attachment | `<bundle>-<version>.tar.gz` | `rocketbox-seniors-2026-12-11.1.tar.gz` |

The archive is a gzip'd tar of the staging folder. Paths inside it are exactly the `path` values of that bundle's
manifest (`scripts/<manifest>` in the backend, for example `templates/female-adult-11/model.glb`), and it holds
nothing else: no `manifest.json` (the publisher writes that one), no `.DS_Store`, no `._*` files, no symlinks.

## Never replace a release

A published release is never edited, re-uploaded or deleted. Any change to any file, however small, is a new
version: a new `version` in `BUNDLES`, a new manifest, a new release. The store keeps every version forever, and
simulations saved against an old version keep loading it. The repository has GitHub's *immutable releases*
setting on, so a published release's tag and attachment cannot be changed.

## Upload a new bundle

1. In the backend, on your PR branch: add the `BUNDLES` entry and generate its manifest from the staging folder.

   ```bash
   node scripts/publish-rocketbox-assets.mjs --bundle rocketbox-seniors --source /abs/path/to/staging --generate-manifest
   ```

2. Pack the staging folder (run inside it; `COPYFILE_DISABLE=1` stops macOS adding `._*` files):

   ```bash
   cd /abs/path/to/staging
   COPYFILE_DISABLE=1 tar --exclude .DS_Store -czf ../rocketbox-seniors-2026-12-11.1.tar.gz .
   ```

3. Check the archive against the committed manifest (from the backend checkout):

   ```bash
   node scripts/publish-rocketbox-assets.mjs --bundle rocketbox-seniors --fetch --archive /abs/path/to/rocketbox-seniors-2026-12-11.1.tar.gz --dry-run
   ```

4. Create the release with the archive as its only attachment:

   ```bash
   gh release create rocketbox-seniors-2026-12-11.1 /abs/path/to/rocketbox-seniors-2026-12-11.1.tar.gz \
       -R polyu-vlab/gptutor-avatar-assets \
       --title rocketbox-seniors-2026-12-11.1 \
       --notes "Bundle rocketbox-seniors, version 2026-12-11.1."
   ```

5. Push the backend PR. Its CI downloads the release and checks every file; it goes red while the release is
   missing or does not match the manifest.

## How the backend consumes a release

- The release URL is derived from `BUNDLES`; there is no other pin:
  `https://github.com/polyu-vlab/gptutor-avatar-assets/releases/download/<bundle>-<version>/<bundle>-<version>.tar.gz`.
  The manifest's per-file size and SHA-256 are the pin.
- `node scripts/publish-rocketbox-assets.mjs --bundle <bundle> --fetch` downloads the attachment without a token,
  extracts it, and refuses a missing, extra or changed file before doing anything else.
- Backend CI (the `checks` job) runs that check for every bundle whose version is not on the store yet.
- After the PR merges, the backend's *Publish Rocketbox assets* workflow publishes the missing bundles to the store
  and verifies them. The frontend's CI refuses a version that the store does not serve yet, so the frontend change
  that uses a bundle merges after the backend one.

Details: the "Publish and verify" section of `src/element/simulation/README.md` in the backend.

## Licence

The Rocketbox avatars are © 2020 Microsoft, released under the MIT licence in `ROCKETBOX-LICENSE.txt`; each bundle
that ships Rocketbox-derived files includes the same notice. The derived faces, textures and masks are GPTutor's own
work and are public.
