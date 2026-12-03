Hi Wood,

this is part 1 from #110: a small library of my own signatures, picked per message, synced through the drive. My use case is exactly the one from the issue: an "External" variant without the private phone number.

## What it does

1. **Storage and sync** (`signature_library.go`). Each signature is `{id, name, html}`. Locally they are `app_settings` rows `signature:<id>` (empty value = tombstone), the same way as the message tags, so no new table or migration. They sync as `CZL Mail/signatures.json` in the personal drive through `drive_sync.go`: `openDriveSyncFile` + conditional `write`, `retryDriveSync`, `mergeTimed` per entry (last writer wins by `updatedAt`), deletions written as `deletedAt` tombstones and dropped after the same 90 days as the templates. `syncDriveSoon` includes it. If you'd rather have it in its own table exactly like the templates, I can change that.
2. **Size cap**: a single signature is limited to 256 KB (`2177`), since data: URI images can make the JSON big. A name is required (`2178`); a damaged sync file is `2169`.
3. **Compose signature menu** gets a **"My signatures"** group next to "Use another signature for this message". Picking one sets the existing `SignatureOverride` without `from` (plus the library id and name), so the preview under the body says *This message uses the "External" signature*, and the sent / draft structure (`div.signature`) doesn't change. The menu also has *New signature* and *Edit "<name>"*, both through `signature-dialog.tsx`, which gets a library mode with a name field. "Make this the identity's signature" is not offered for library signatures (left out of the first version, as you said).
4. **Settings > Identities** gets a "My signatures" list to add, edit and delete them.

![My signatures in the compose menu](https://github.com/maciii/czlmail/raw/pr-assets/signature-library/compose-menu.png)

![My signatures in Settings](https://github.com/maciii/czlmail/raw/pr-assets/signature-library/settings.png)

## Tests

- New `signature_library_test.go`: saving / renaming / deleting (tombstone), name required, size cap, and the file merge (last writer wins both ways, tombstones written and read back, expired tombstones not written).
- `go vet ./...`, `go test ./...`
- `pnpm exec tsc --noEmit`, `pnpm test:i18n` (22/22), `pnpm test:settings-search`, eslint on the changed files (no new findings)
- Manually on Windows against a test Stalwart: create two signatures in Settings, pick one in compose, save the draft and reopen it, send; check that `CZL Mail/signatures.json` appears in the drive.

## Not in this PR / questions

- Making a library signature the default for an identity.
- Independent of the other two parts from #110; the three PRs merge cleanly in any order.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
