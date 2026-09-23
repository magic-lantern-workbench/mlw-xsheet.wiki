Several people can use one server at the same time. Every browser tab has its own editing
session: the open document, unsaved edits, undo/redo history, validation results, and XSheet
view. Preferences and the chosen schema are saved per user (per browser, via a cookie), so they
survive reloads and carry over to that user's other tabs. The server keeps them in
`NICEGUI_STORAGE_PATH`.

# Documents are Shared

Everyone sees the same files in the data directory. If you save a file
that someone else has saved since you opened it, you're asked before overwriting their changes.
There are no user accounts, so a "user" is a browser, not a person. Clearing cookies or
switching browsers starts fresh settings.