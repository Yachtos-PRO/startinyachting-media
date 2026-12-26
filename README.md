# StartinYachting Media

Public release media for StartinYachting social publishing.

## Structure

- `video/` — release-ready video masters.
- `images/` — release-ready images, teaser cards and Story cards.
- `MEDIA_INDEX.md` — file inventory, byte sizes, SHA-256 checksums and intended use.

## Release rules

1. Do not overwrite an existing release asset. Add a new, descriptive filename for a new version.
2. Preserve approved masters exactly; do not re-encode video or alter images during upload.
3. Update `MEDIA_INDEX.md` in the same commit as the media files.
4. For publishing, use a raw URL pinned to the exact commit SHA, not a branch URL or a temporary signed URL:
   `https://raw.githubusercontent.com/Yachtos-PRO/startinyachting-media/<commit-sha>/<relative-path>`
5. Before using an asset, verify anonymous access, byte size and SHA-256 against the index.
6. Do not store access tokens, passwords, cookies or other credentials in this repository.

## Verification

From the repository root:

```bash
sha256sum video/* images/*
```

Compare the results with `MEDIA_INDEX.md`. A successful upload alone does not prove that a social network published the asset; publication status is tracked separately.
