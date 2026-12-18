# Agent guidance

This repository stores GPTutor's 3D-people asset bundles as GitHub release attachments. Git holds only the docs and
the licence; never commit asset files.

- One release per bundle version. Tag and title `<bundle>-<version>`, one attachment `<bundle>-<version>.tar.gz`.
  `<bundle>` is the key and `<version>` the version in `BUNDLES` in `polyu-vlab/gptutor-backend`'s
  `scripts/publish-rocketbox-assets.mjs`.
- The archive's paths are exactly the `path` values of that bundle's manifest in the backend, with no other file
  (no `manifest.json`, `.DS_Store`, `._*` or symlink).
- Never edit, re-upload or delete a published release; any change is a new version. Immutable releases are on.
- Upload steps (pack, check with `--fetch --archive ... --dry-run`, `gh release create`) are in `README.md`, section
  "Upload a new bundle". Follow them exactly.
- Publishing to the store is the backend's job (CI check plus the *Publish Rocketbox assets* workflow); nobody uploads
  to the store by hand. Backend docs: "Publish and verify" in `src/element/simulation/README.md`.
