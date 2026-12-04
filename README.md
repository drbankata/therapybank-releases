# Therapybank releases

Signed update files for Therapybank, read by **Therapybank Setup** ("Check for updates") at the practices.

- `index.json`: the list of the newest update for each edition, signed in `index.sig` with the seller's key.
- `files/*.bankupdate`: the update files, each signed on its own.

Therapybank Setup uses a file only when both signatures check out. This repository holds no code, no keys and no practice data.
Published with `release.ps1` from the Therapybank source.
