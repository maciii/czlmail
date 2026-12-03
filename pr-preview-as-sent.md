Hi Wood,

this is part 3 from #110, the smallest one: a way to see the whole message the way it will be sent, before sending it.

## What it does

1. **"Preview as sent" button** in the compose toolbar (eye icon, next to templates). It opens a dialog that renders exactly the HTML `buildRequest()` assembles (body + `-- ` separator + signature + quote) in the reading pane's `EmailBody`, i.e. the same sandboxed iframe a received message is shown in, with the same light / dark handling and the remote-image blocking.
2. Above the body it lists From / To / Cc / Bcc / Subject and the attachment names, so the dialog answers "what exactly is going out".
3. Inline images of the quoted original are mapped from `cid:` to local URLs like in the reading pane (`previewImages`), so they show up in the preview too.

The HTML is taken once when the dialog opens (`buildRequest().htmlBody`), so nothing in the compose flow, drafts or sending changes.

![Preview as sent](https://github.com/maciii/czlmail/raw/pr-assets/preview-as-sent/preview-light.png)

## Tests

- `go vet ./...`, `go test ./...`
- `pnpm exec tsc --noEmit`, `pnpm test:i18n` (22/22), eslint on the changed files (no new findings)
- Manually on Windows: reply with a quote and inline images, a new message with a signature and attachments, light and dark theme; the preview matches what arrives in the recipient's mailbox.

## Not in this PR

- The preview is read-only; edits still happen in the compose pane.
- It works independently of the other two parts from #110 (signature library, editable quote); the three PRs don't depend on each other and merge cleanly in any order.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
