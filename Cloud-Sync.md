English | [中文](云同步配置)

# Cloud sync

Syncs settings, local favorites, browsing history and reading progress between devices. There are three ways:

| Way | What you need | Deletions reach other devices | Status |
| --- | --- | --- | --- |
| S3-compatible storage (Cloudflare R2 included) | a bucket and its access keys | no | released |
| WebDAV (Jianguoyun, for example) | a WebDAV account | no | released |
| Sync server (database) | a Cloudflare Worker and D1 database you deploy, see [Sync service](Sync-Service) | yes | released (since 8.0.37) |

**Every device should use the same way.** The three do not share data.

## Opening the settings

`Setting` → `Advanced` → `Cloud Sync Settings` (named `WebDAV/S3 Sync Settings` before 8.0.37).

- The other options show once `Enable Sync` is on.
- In `Sync Provider`, choose `S3-Compatible Storage`, `WebDAV` or `Sync server (database)`.
- Fields save themselves about half a second after you stop typing; there is no save button.
- Tap `Test Connection` and wait for "Connection Successful" before syncing.

## S3-compatible storage

| Setting | What goes there |
| --- | --- |
| Endpoint | The host name only, without `https://`. For Cloudflare R2: `<account id>.r2.cloudflarestorage.com`. |
| Access Key, Secret Key | The access keys of the bucket. |
| Bucket Name | `jhentai-sync` by default. Create the bucket first. |
| Region | `auto` for Cloudflare R2 (the default); otherwise the bucket's region. |
| Object Key Prefix | Optional, e.g. `jhentai-sync/`; a trailing `/` is added. Keeps the app's files apart from the rest of the bucket. |
| Use SSL | On by default. |

With Cloudflare R2: create a bucket in R2, then an API token with read and write access to it, which gives the Access Key ID and Secret Access Key; the account id for the endpoint is on the R2 overview page.

`Test Connection` checks that the bucket exists.

## WebDAV

| Setting | What goes there |
| --- | --- |
| Server URL | `https://dav.jianguoyun.com/dav/` (Jianguoyun) by default. |
| Username | Required. |
| Password | For Jianguoyun, the app password created for third-party apps, not the login password. |
| Remote Path | `/JHenTaiConfig` by default. No trailing `/`. The folder is created if missing. |

`Test Connection` only checks that the server answers, not that the remote path can be written; the first successful sync confirms it.

## What is synced

`Sync Now` lets you pick the types, all checked by default; automatic syncs always sync every type.

| Type | Contents |
| --- | --- |
| Read Progress | Reading progress of every source, Komga included. |
| Quick Search, Search History | The merged search history keeps at most 50 entries. |
| Block Rules | Only rule groups this device does not have yet are imported. |
| Gallery History | |
| nhentai Favorites, wnacg Favorites, JM Favorites, Tachiyomi Favorites | Favorites kept on the device. |
| Sync settings | The sync settings themselves, storage credentials included; the provider and switches are not part of it. |
| Komga server | Server URL, username, password and API key. |
| nhentai API Key | |
| Telegraph bot | The eh2telegraph address and token. |
| JM account | |
| E-Hentai account | The account and the cookies that belong to it; each device fetches its own igneous. |
| Tachiyomi extensions and repositories | The added extension repositories and installed extensions; extensions installed from a repository are installed on the other devices too, those installed from a file are not. See [Tachiyomi extensions](Tachiyomi-Extensions). |
| Tachiyomi source settings | Each extension's settings, which may hold site logins. |

Not synced: the source chosen, the JM lines, the nhentai and wnacg domains.

## When sync runs

With `Auto Sync on Startup` on, sync also runs by itself:

- when the app starts;
- when the app comes back to the foreground: a full sync if the last one was more than 30 seconds ago, otherwise reading progress only;
- after every 5 new history entries;
- reading progress when the reader closes;
- when logging in to or out of nhentai or JM.

By hand:

- `Sync Now`, with a choice of types;
- tapping the title of any site's home page syncs everything and shows a progress bar under it.

One sync runs at a time, for at most 15 minutes. A failed automatic sync shows no message, only a log entry; use a manual sync to check.

## How data is merged (S3 and WebDAV)

- **Deletions are not synced.** Lists are merged as unions, so a favorite or history entry deleted on one device comes back from another device's copy. Use the sync server if deletions should reach other devices.
- When both devices changed the same entry, the newer change wins.
- When the remote file exists but cannot be read, the sync stops without overwriting it.
- When there is no remote file, the sync counts as the first one and uploads this device's data.
- Data written by a newer version that this version does not know is kept as it is.
- The provider, `Enable Sync` and `Auto Sync on Startup` are each device's own and are not changed by another device's sync settings (before 8.0.37 they travelled with "syncSetting").
- When sync types are added, 8.0.27 and earlier delete the remote data they do not know; keep syncing devices on 8.0.28 or later.

## History versions (S3 and WebDAV)

With `Enable History` (in `History Version Settings`), every upload also keeps a dated copy. `Max Versions` is 10 by default and `Auto Cleanup` is on; `View History` restores or deletes a version.

## Sync server

- Data is stored item by item in a database; each sync transfers only what other devices wrote since.
- Deletions (unfavoriting, removing history) reach other devices; for the same item the later change wins.
- Deployment: see [Sync service](Sync-Service). In the app, choose `Sync server (database)`, fill in `Server address` and `Token`, then tap `Test Connection`.
- After switching from the sync server back to S3 or WebDAV, the first sync uploads everything once.

## Export and import

`Setting` → `Advanced` → `Export Data` saves the items you pick as `JHenTaiConfig-<time>.json`; `Import Data` reads such a file. The file contains the credentials of sync and of your accounts, so keep it safe.

## Common errors

| Message | Cause and what to do |
| --- | --- |
| Connection Failed | Wrong address, keys, bucket name, or no network. An S3 endpoint has no `https://`. |
| Sync Failed: Sync already in progress | Another sync is running; wait for it. |
| Sync Failed: Sync timed out after 15 minutes | Slow network or much data; retry on another network. |
| Sync Failed: …Remote config exists but could not be downloaded | The remote file is there but could not be downloaded, usually a network or permission problem. The sync stopped and the remote file was not overwritten. |
| Sync Failed: WebDAV server URL and username are required | The WebDAV server URL or username is empty. |
