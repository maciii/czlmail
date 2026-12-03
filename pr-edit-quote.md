Hi Wood,

this is part 2 from #110: actions on the quoted original in the compose pane, so a long thread doesn't have to be quoted in full in every reply.

## What it does

1. **Two small buttons on the "Show quoted original email" line**: *Edit quote* (pencil) and *Remove quote* (trash). They sit inside the `<summary>`, so they call `preventDefault()` and don't toggle the quote.
2. **Remove quote** drops the quote from this message. The toast has *Undo*.
3. **Edit quote** opens the quote in its own dialog (`quote-dialog.tsx`), with the same *Visual / HTML source* switch as the signature dialog. As you suggested, only the original's content goes into the editor: for a reply the inside of the `blockquote`, for a forward everything after the forward header. The intro line / forward header and the outer `div.czl-quote` with its inline styles stay untouched (`quoteContent()` / `withQuoteContent()` in `lib/html.ts`), so saving and reopening drafts (`splitDraftHtml`) work as before. Formatting inside the original may get simplified by TipTap, but only for this message; the HTML source mode is there when that matters. Closing the dialog without changes leaves the quote as it was.
4. Inline images (`cid:`) are shown through local URLs while editing and written back as `cid:`.
5. After the quote was removed or edited, inline parts that are no longer referenced anywhere in the message are not sent, so they don't turn into extra attachments for the recipient. Without a change the attachment list is the same as today.

![Quote actions](https://github.com/maciii/czlmail/raw/pr-assets/edit-quote/quote-actions.png)

![Edit quote dialog](https://github.com/maciii/czlmail/raw/pr-assets/edit-quote/quote-dialog.png)

## Tests

- `go vet ./...`, `go test ./...`
- `pnpm exec tsc --noEmit`, `pnpm test:i18n` (22/22), eslint on the changed files (no new findings)
- Manually on Windows: reply and forward; remove + undo; edit in visual and in source mode; save the draft, close and reopen it (the edited quote comes back, still collapsed under "Show quoted original email"); send and check the received message and its attachments.

## Not in this PR / questions

- **Keep only the last message** is left out, as you suggested; cutting nested blockquotes and Outlook separators reliably needs more work.
- Independent of the other two parts from #110; the three PRs merge cleanly in any order.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
