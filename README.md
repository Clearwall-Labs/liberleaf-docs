# Liberleaf

**Your PDFs are your business. Keep them that way.**

**[Website](https://clearwall-labs.github.io/liberleaf-docs/)** · **[How it keeps you safe](SECURITY-DESIGN.md)** · [Features](FEATURES.md) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md) · [Privacy](PRIVACY.md)

Edit pages, fill forms, mark up, turn scans into searchable text and truly redact, all on your own computer. No ads. No account. No tracking. No uploads.

PDFs can carry attacks, so Liberleaf has three lines of defense: the engines that draw pages and read scans are locked in a sandbox, the rest of Liberleaf's code that reads them is written in memory-safe Rust, and, if you turn it on, your antivirus checks each PDF before it opens. Scripts inside a PDF never run. Links show where they really go before you click through. And when you redact something, Liberleaf doesn't just cover it: it deletes it, then checks that it's gone.

Long document? Switch to a clean, distraction-free reader, or have it read aloud, without your file leaving your computer.

**Status: alpha.** Liberleaf already handles most everyday PDF tasks. New features and security improvements are added often. It's still being tested, so keep a backup of important files. **High on the roadmap:** editing existing text and digital signatures. There's no public release yet. The source is currently private and is planned to go public under the AGPL.

**Want to help test?** We're working toward a first public release soon and are looking for volunteer alpha testers on Windows. [Here is how to join](https://clearwall-labs.github.io/testing.html).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/main-dark.png">
  <img src="docs/images/main-light.png" alt="Liberleaf with a sample report open: tasks on the left, one row of annotation tools, the page with a highlight, and two comments beside it.">
</picture>

## What sets it apart

- **Redaction that deletes, then checks.** A black box drawn over text often leaves the text in the file. Liberleaf removes the content, checks the copy, and won't save it if a check fails. A second, separate PDF reader does part of that check. It can also find and remove the same words in the rest of the file's text. In scans and pictures, draw boxes instead.
- **Three lines of defense against harmful PDFs.** The engines that draw your PDFs and read scans are locked in a sandbox that blocks them from opening your files, reaching the network or starting programs. Each tab gets its own by default. The rest of Liberleaf's code that reads your file is written in memory-safe Rust, and scripts inside a PDF never run: the PDF engine is built without JavaScript. The third is off until you turn it on: your antivirus checks each PDF before it opens. That includes the attachments and scripts inside a password-protected PDF once you unlock it, where an antivirus can't normally look. [How it works, with pictures](SECURITY-DESIGN.md).
- **Links show where they really go.** You see a web link's whole address before it opens, with a warning for letters from other alphabets and other tricks. You can look up what services such as VirusTotal know about it first (they get the address, a fingerprint of it, or only the site's name).
- **Compression without guessing.** See what each choice saves, what it costs, and the exact new size, before you save. Text stays text.
- **A reader for long documents.** Only the text, in the size, spacing and colors you like. Repeated page headers and numbers are left out. Have it read aloud, with each word marked, by the voices on your computer.
- **Bookmarks for files that have none.** Liberleaf can suggest an outline from the headings. You check it before it's added.
- **Scans become searchable on your own computer.** Many online tools need you to upload the file first. Liberleaf doesn't (English only for now).
- **Your original is safe.** Liberleaf asks before it first saves into your file, edits can be undone until you save page changes, and a crash while saving can't leave you with half a file. If a damaged PDF crashes the drawing engine, your unsaved changes stay open.

All of it is in the free app. There's no paid version to unlock.

## What works today

These work in the current test builds, **on Windows only for now**, including the sandbox and read aloud. The [feature guide](FEATURES.md) has the details.

| Task | What you can do |
|---|---|
| **Read** | Tabs and separate windows, split view, search, thumbnails, bookmarks (with suggestions), dark or colored pages, a distraction-free reader, read aloud, and your place kept if you want |
| **Mark up** | Highlight, underline, strike out, notes, text boxes, shapes and pen; recolor marks, and move or resize shapes; comments with replies; copy a piece of a page as a picture |
| **Edit** | Rotate, delete, move, insert, extract, split and combine pages; fill and flatten forms; compress; add searchable text to scans |
| **Protect** | True redaction, passwords with AES-256 encryption, link warnings, an optional antivirus check, a safer way to print files you don't trust |
| **Make it yours** | Side rail or classic menus, eight themes, find any command with Ctrl+K, installed or as a portable copy |

## What is planned

- **High on the list:** editing existing text, and digital signatures
- **Sign, stamp and pictures:** a picture of your signature, stamps, watermarks, page numbers, pictures to PDF and back
- **Safety tools:** see what's hidden in a PDF, make a safe copy, find emails and ID numbers to redact
- **Export and listening:** text, Markdown, HTML and Word; more natural voices; audiobooks with chapters
- **For study and work:** compare documents, create forms, citations, batch jobs
- **macOS and Linux**

None of these are finished yet. The [roadmap](ROADMAP.md) has the full list.

## Project health

<!-- project-health:start (filled in by a script) -->
- **518 automated tests pass** (411 for the PDF engine and app, 107 for the interface). Last full run: Jan 2, 2027, build 0.1.0-dev.168.
- **Security tests:** on Windows, tests run a small test program in the same sandbox the PDF reader uses, and confirm it can't read or write your files, open a network connection, start programs or get into another tab's sandbox.
- **Security tests:** the redaction check is itself tested on 24 sample PDFs, most with something left behind on purpose. It has to catch every leak and pass every clean file.
- **Checked on every push to the main version:** the engine and app tests on Windows and Linux, and the interface tests on Linux; strict code checks; damaged and random files thrown at the PDF code (fuzzing); known security problems and licenses of every Rust library; Liberleaf's own memory-unsafe code stays inside four listed parts.

<sub>168 commits since Nov 16, 2026. Last code update: Jan 2, 2027. Figures as of Jan 2, 2027.</sub>
<!-- project-health:end -->

## Privacy and security

No ads, accounts or tracking, and Liberleaf never uploads your documents. In our last test, Microsoft's WebView2, which draws the windows, asked for nothing online by itself. [Privacy](PRIVACY.md) says exactly what does and doesn't go online, and [How Liberleaf keeps you safe](SECURITY-DESIGN.md) shows how it works and where its limits are.

Found a security problem? Please [report it privately](SECURITY.md).

## More

- [Questions and answers](FAQ.md)
- [How AI is used to build Liberleaf](AI-DISCLOSURE.md)
- [Using the Liberleaf name and logo](TRADEMARKS.md)
- [Ideas and corrections](https://github.com/Clearwall-Labs/liberleaf-docs/issues): open an issue. Issues are public, so leave out personal details.
- [Clearwall Labs](https://github.com/Clearwall-Labs), who make it

This repository holds Liberleaf's public pages, not its source. The pages are licensed under [CC BY-SA 4.0](LICENSE.md), without the [names and logos](TRADEMARKS.md).
