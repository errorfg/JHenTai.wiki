English | [中文](新增功能一览)

# What this fork adds

This fork is built on [JHenTai](https://github.com/jiangtian616/JHenTai): the reader, every E-Hentai feature, the layouts and the download system come from upstream. Below is what it adds; for E-Hentai itself, see the [upstream wiki](https://github.com/jiangtian616/JHenTai/wiki).

Features marked "in testing" are not in a release yet.

## More sources

| Source | Main features | Guide |
| --- | --- | --- |
| nhentai | Search, details, online reading, downloads, favorites; mirror domains; with an API key, archive and torrent downloads, comments, related galleries, account favorites and more | [Sources](Sources#nhentai) |
| wnacg | Search, browsing, details, reading, downloads, local favorites, link jumping | [Sources](Sources#wnacg) |
| JM (18comic) | Home, categories, rankings, weekly picks, search and album-number jump, chapters, descrambling, login, line selection | [Sources](Sources#jm) |
| Komga | Libraries, series, filters and search, offline downloads, two-way reading-progress sync | [Komga](Komga) |
| Local and PDF | Local image folders, a PDF library, archive import and preview | [Sources](Sources#local-folders-and-pdfs) |

Shared by all sources: the source picker at the top of the navigation drawer, one login page, the `EH` button on details pages (searches the title on E-Hentai), and favorites shown mixed or separately.

## Cloud sync

- S3-compatible storage (Cloudflare R2 included) and WebDAV;
- a sync server (Cloudflare Worker + D1, deletions synced too; in testing);
- reading progress, history, searches, block rules, the favorites of every source, the Komga server, the nhentai API key, the JM account and the Telegraph bot are synced.

See [Cloud sync](Cloud-Sync) and [Sync service](Sync-Service).

## Reading

- Upscale while reading: pages upscaled in the background on desktop (experimental); phones and tablets use an upscaling service on another computer (in testing). See [Upscale while reading](Real-time-Upscaling).
- Multi-chapter JM albums and Komga series continue into the next chapter or book while scrolling.
- On phones and tablets, the top-bar auto page-turn button became a brightness lock (in testing).

## Watched list (in testing)

Galleries scrolled past count as read and show faded next time; a progress page shows what was read and what was not on a timeline; where you left off is remembered, and bookmarks can be added by hand; a details page can jump to its gallery's place in the watched list. See [Watched progress](Watched-Progress).

## Other

- A `Telegraph` button on details pages sends the gallery to a self-hosted eh2telegraph. See [Send to Telegraph](Send-to-Telegraph).
- Client-side filters on Popular and Ranklist; multi-tag selection on details pages.
- A floating button to switch orientation in the mobile layout, for foldables.
- The in-app update check, About page and AltStore source point to this fork; the update check compares build numbers, so build-only fixes are offered.
- Flutter 3.44, which fixes dialogs closing by themselves on iPadOS 26.1 and later.

## See also

- [FAQ](FAQ)
- [Building from source](Building-from-Source)
