Several people can use one server at the same time. Every browser tab has its own editing session: the open document, undo/redo history, validation results, and XSheet view. Some things are saved per logged-in user, in **Valkey**, so they survive reloads and server restarts and follow that user to any browser or tab they log in from (and are not shared with anyone else using the same browser):

* **Preferences** (including the Sketchpad's text type and size) and the chosen schema, and whether the XML tab is shown (XML > XML Editor).
* **Recent files** (File > Open Recent) and the folder File > Open starts in.
* **Unsaved changes.** Edits are saved as a draft as you type. Reloading the page (or opening a new tab) reopens the document you were last working on, with your unsaved changes and the * indicator; Undo takes you back to the saved text. Each file keeps its own draft, so if you switch to another file without saving, reopening the first one asks whether to restore its changes. A draft is removed when you save, or when you close the file and choose not to save. A never-saved document is restored too.

Documents are shared: everyone sees the same files in the data directory. If you save a file that someone else has saved since you opened it, you're asked before overwriting their changes.

# Per-user storage in Valkey

**Valkey** is the open-source (BSD-3-Clause), Redis-compatible in-memory database from the Linux Foundation; the app talks to it with the standard Redis protocol. _compose.yaml_ runs a valkey service (_valkey/valkey:8-alpine_, append-only persistence in the _valkey-data_ volume, not published on the host; the development override publishes it on 127.0.0.1:6380 for inspection) and points the app at it. These environment variables control it (in _**.env**_):