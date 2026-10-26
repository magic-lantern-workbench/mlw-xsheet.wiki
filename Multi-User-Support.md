# Features

Several people can use one server at the same time. Every browser tab has its own editing session: the open document, undo/redo history, validation results, and XSheet view. Users are now distinguished by user/role accounts that are registered with a **Keycloak** server. Magic Lantern Workbench provides a Docker Compose configuration for _Keycloak_ via the mlw-platform open-source project; however, mlw-xsheet may be configured to use another _Keycloak_ server if necessary or desired.

Some things are saved per logged-in user, in **Valkey**, so they survive reloads and server restarts and follow that user to any browser or tab they log in from (and are not shared with anyone else using the same browser):

* **Preferences** (including the Sketchpad's text type and size) and the chosen schema, and whether the XML tab is shown (XML > XML Editor).
* **Recent files** (File > Open Recent) and the folder File > Open starts in.
* **Unsaved changes.** Edits are saved as a draft as you type. Reloading the page (or opening a new tab) reopens the document you were last working on, with your unsaved changes and the * indicator; Undo takes you back to the saved text. Each file keeps its own draft, so if you switch to another file without saving, reopening the first one asks whether to restore its changes. A draft is removed when you save, or when you close the file and choose not to save. A never-saved document is restored too.

Documents are no longer shared (pre v1.6.0 release behavior). Instead, _mlw-xsheet_ has been integrated with the Magic Lantern Workbench **mlw-storage** solution to provide a remote back-end server for storing and managing the exposure sheets in the user's private storage location.

# Keycloak Integration

**Keycloak** is an open source solution for user/role management. _mlw-xsheet_ has been integrated with this utility to provide user logins. That means users and their roles must be pre-defined in the _Keycloak_ database.


# Per-user Storage in Valkey

**Valkey** is a service that is bundled with the default _mlw-xsheet_ application (as a Docker Compose utility).

**Valkey** is the open-source (BSD-3-Clause), Redis-compatible in-memory database from the Linux Foundation; the app talks to it with the standard Redis protocol. _compose.yaml_ runs a valkey service (_valkey/valkey:8-alpine_, append-only persistence in the _valkey-data_ volume, not published on the host; the development override publishes it on 127.0.0.1:6380 for inspection) and points the app at it.

These environment variables control it (in _**.env**_):

| Variable | Meaning |
|----------|---------|
| MLW_VALKEY_URL | The server, default valkey://valkey:6379/0. Set it empty to turn Valkey off. |
| MLW_VALKEY_PASSWORD | Optional: the password Valkey requires (given to both Valkey and the app). |
| MLW_VALKEY_PREFIX | Prefix of every key; default mlw:xsheet. |
| MLW_VALKEY_HOST_PORT | Development only: the localhost port Valkey is published on; default 6380. |

If Valkey is off, or can't be reached, the app falls back to the old behaviour: the same data is kept per browser (by cookie) in NICEGUI_STORAGE_PATH, and a note is written to the server log.

# Per-user Storage in mlw-storage

_mlw-xsheet_ has now been integrated with **SFTPGo** to provide access to remote storage. The Magic Lantern Workbench project, _mlw-storage_, provides a wrapper around _SFTPGo_ to provide Keycloak integration for user/role management and per-user storage solutions for local file systems and removable media (i.e. USB Drive/HDD/SDD).

Users who log in with _Keycloak_ can open and save exposure sheets in their own file storage on an _mlw-storage_ server (SFTPGo behind a gateway; see that project's User Guide) instead of the _mlw-xsheet_ server's data folder. It is set up per user: the storage server decides each user's root folder from their _Keycloak_ identity, and _mlw-xsheet Profile_ shows which storage and folder is in use, as found when they logged in (Storage, Storage folder, Storage access).

## What is needed.

The _mlw-storage_ stack running with its _Keycloak_ login enabled and reachable from the app (in development, on the _mlw-platform_default_ network, as _mlw-proxy_); users who hold the _Keycloak_ role **mlw-user**.

Set these in **.env**:

| Variable | Meaning |
|----------|---------|
| MLW_STORAGE_URL | The gateway's HTTP address, e.g. http://mlw-proxy:8000. Empty turns storage off. |
| MLW_STORAGE_SFTP_HOST / MLW_STORAGE_SFTP_PORT | The SFTP address; default the URL's host, port 2222. |
| MLW_STORAGE_NAME | A label shown in Profile and the dialogs; default mlw-storage. |
| MLW_STORAGE_REQUIRED_ROLE | The Keycloak role the storage server requires, used in messages; default mlw-user. |
| MLW_STORAGE_READONLY_ROLE | The role that makes a user's storage read-only on the server, if it has one (Profile then shows Read-only). |
| MLW_STORAGE_HOST_KEY | The SSH host key fingerprint to require (SHA256:...). Without it, the first key seen is remembered and must not change. |
| MLW_STORAGE_TIMEOUT | Seconds to wait for the storage server; default 8. |