# MarkDown Blogs — User Guide (v0.75)

**Ditch heavy WordPress setups. Read, write, and publish a fast, self-hosted Markdown blog over SFTP—all from one tiny, all-in-one macOS app.**

## Welcome

Publishing your own blog shouldn’t feel like maintaining a power plant. Over the years, the web has gotten buried under bloated dashboards, fragile plugins, constant security updates, and algorithmic noise.

**MarkDown Blogs** is a calm alternative: write your posts in simple Markdown, keep your blog on your own web space with a lightweight PHP page, and handle the entire routine—**Read, Write, and Publish**—inside one app.

> **Early Prototype Notice (v0.75):** Think of this release as a **first working prototype** to show what’s possible, not finished consumer software. **There are still a lot of bugs**—things can fail quietly, menus or states can get stuck, and edge cases aren’t polished yet. Please keep backups of your posts and website files before trying it out.

## What You Can Do

* **Everything in one place:** Read your blog, draft in Markdown, and publish without juggling separate editors, builders, and upload tools.
* **Direct SFTP publishing:** Send your posts straight to your own hosting account.
* **No WordPress required:** Uses a simple PHP blog setup instead of databases, heavy themes, or plugin stacks.

## Installing on Your Mac

No coding or Terminal steps are needed—just download **`MarkDownBlogs-0.75.dmg`** from the Releases section on GitHub.

1. Double-click **`MarkDownBlogs-0.75.dmg`** to open it.
2. Drag **`MarkDown Blogs`** into your **Applications** folder.
3. Eject the disk image in Finder (click the eject icon next to it).
4. Open **MarkDown Blogs** from your **Applications** folder.

### If macOS blocks the app the first time
Because this prototype isn’t notarized through a paid Apple developer program yet, macOS may show a warning on first launch:
* Right-click (or Control-click) **MarkDown Blogs** and choose **Open**, or
* Open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

## Getting Your Website Ready

Before publishing, make sure you have:
* A web hosting account that supports **PHP** and **SFTP**.
* Your SFTP login details (server address, username, password or key, and target folder).
* A backup of whatever is currently in that folder.

Inside the app, you can set up your connection, generate/upload the Markdown index page when prompted, and publish your posts.
## What to Expect (Known Rough Edges)

* **Expect bugs:** Saving, syncing, or SFTP actions may occasionally throw unclear errors or require restarting the app.
* **Work-in-progress polish:** Layout details, error messages, and recovery flows are still rough.
* **Safe habit:** Draft important writing in a folder you also back up elsewhere so nothing is ever lost during a test run.
