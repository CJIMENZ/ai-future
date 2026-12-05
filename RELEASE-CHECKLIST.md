# Video series release checklist

Use this checklist for each cut. Record release evidence in a durable project log. Keep internal file IDs and access details in the private log.

Use one row per cut: `series / episode / edition / status / source tag or commit / export SHA-256 / Drive file and checksum / GitHub release asset and digest / YouTube video and playlist / verified at (UTC)`. Add the exact recipe tag or commit when a public recipe exists. Leave unverified fields blank or mark them unknown; don't infer a match from title or size.

## Private Drive · working masters and sources

- [ ] Save the working master, editable project, source media, captions, and rights notes in the series’ restricted Drive folder. Example names: `sample-episode-03-master-v02.mp4`, `sample-episode-03-project-v02.zip`, and `sample-episode-03-en.vtt`.
- [ ] Open the saved files through the authorized agent connection. Record the folder, file IDs or versions, and the access check in the private log. If Drive provides a SHA-256 checksum, compare it with the original export. A chat attachment alone is insufficient.
- [ ] Keep private drafts and material with unresolved rights or privacy approval in restricted storage. Check distribution permission for each destination before moving a cut into a public release.

## YouTube · public final cuts

- [ ] Publish the cleared final export, such as `sample-episode-03-final-v01.mp4`, on the series’ channel and add it to the appropriate public playlist.
- [ ] Check the watch page and playlist signed out. Confirm playback, title, channel, captions when provided, visibility, and playlist order. Record the exact uploaded edition and export checksum, watch URL, video ID, playlist URL, and verification date. Playback on YouTube verifies distribution, not byte-for-byte equality with the export.

## GitHub Pages and Releases · public project catalog and assets

- [ ] Update the public project’s Pages catalog with the exact public title and watch link. Identify cleared experiments explicitly, for example `Sample Episode 03 — Lighting Experiment`.
- [ ] Put cleared, versioned downloads in a GitHub Release, such as tag `sample-episode-03-v1.0.0` with asset `sample-episode-03-lighting-experiment-v1.0.0.mp4`. Label each asset’s version and status in the release notes. Keep files with unresolved rights or privacy approval in restricted storage.
- [ ] Verify the Pages deployment commit and load the catalog signed out. Open each watch link and test each published Release asset download. Record the commit, live page, release tag, download URL, and checksum when available. Compare the Release asset digest with the export checksum for the same bytes; use a separate checksum for derivatives or alternate encodes.

## GitHub profile · public series links

- [ ] Update only the profile’s Video series section. Use separate links for the public project repository, watch site, and verified public series playlist where each exists. Label the official course site and the current playlist edition accurately.
- [ ] Check the rendered profile signed out. Open every new link and record the profile commit and verification date. Add playlist links once the relevant public playlists contain released videos.
