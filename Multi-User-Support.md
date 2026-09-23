Several people can use one server at the same time. Every browser tab has its own editing
session: the open document, undo/redo history, validation results, and XSheet view. Some things
are saved per user (per browser, via a cookie), so they survive reloads and server restarts
and carry over to that user's other tabs. The server keeps them in `NICEGUI_STORAGE_PATH`:

- **Preferences** and the chosen schema.
- **Unsaved changes.** Edits are saved as a draft as you type. Reloading the page (or opening
  a new tab) reopens the document you were last working on, with your unsaved changes and the
  `*` indicator; Undo takes you back to the saved text. Each file keeps its own draft, so if you
  switch to another file without saving, reopening the first one asks whether to restore its
  changes. A draft is removed when you save, or when you close the file and choose not to save.
  A never-saved document is restored too.

# Documents are Shared

Everyone sees the same files in the data directory. If you save a file
that someone else has saved since you opened it, you're asked before overwriting their changes.
There are no user accounts, so a "user" is a browser, not a person. Clearing cookies or
switching browsers starts fresh settings.

# Documents Survive Page Reload

Unsaved edits now survive a page reload. They're saved per user as you type, and each file keeps its own draft.

## How it works

- Reload or a new tab: reopens the document you were last working on, with your unsaved changes and the * marker. Undo takes you back to the saved text.
- Other users: never see your drafts.
- Server restart: drafts survive it.
- Switching files without saving: the first file's draft is kept. When you reopen that file, you're asked whether to restore it (Restore / Discard).
- Saving: removes the draft. If the file changed on disk since your draft was started, the earlier overwrite warning still appears.
- Close → don't save: throws the draft away.
- Never-saved documents: they're restored too.