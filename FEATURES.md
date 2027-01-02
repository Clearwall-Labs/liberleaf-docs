# Liberleaf features

Unless it says otherwise, everything on this page works in the current test builds. There's no public release yet. Planned features are only in the [roadmap](ROADMAP.md).

**Windows only for now,** including the sandbox and read aloud. We test it on Windows 11 (64-bit Intel or AMD). macOS and Linux are planned.

## Read

- **Everyday viewing.** Continuous scrolling, thumbnails, and zoom to fit the width, the page, or 25 to 400%. Only the pages near the screen are drawn, to keep large files quick.
- **Tabs and windows.** Drag a tab out into its own window and back, or go full screen. Bring back a closed tab with Ctrl+Shift+T.
- **Split view.** The same document twice, or two side by side.
- **Find.** Match case, whole words, and words split over two lines. Alt+Left takes you back to where you were.
- **Select and copy text** by word, by line, or across pages. Copied paragraphs usually come out whole, with words split at the end of a line joined. Or copy the lines as they are on the page. Columns are usually put in the right order.
- **Document properties.** Title, author, dates, page sizes, fonts, and what a protected file allows. A tab's right-click menu can copy the file's path or show it in its folder.
- **Bookmarks, even when there are none.** Jump to sections; add, rename, move and delete bookmarks. If a file has none, Liberleaf can suggest an outline from its headings. You go through it before anything is added.
- **Immersive reader.** Only the text, with a choice of fonts, sizes, spacing and colors, and a line focus of one, three or five lines. It fills the window or sits beside the page. Two-column papers usually read in the right order, and page headers and numbers that repeat are left out. Tables and forms read less well.
- **Read aloud.** Each word is marked as it's read. Start at any word and set the speed from 0.5 to 4. It uses only the voices on your computer.
- **Page colors.** Light text on dark pages, sepia, or your own colors, while pictures keep theirs. Or invert everything, pictures too. Only the screen changes, never the file or what you print.
- **Pick up where you left off.** Tabs, pages and recent files come back, if you say yes. The list stays on your computer. You can clear it or take one file off.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reader-dark.png">
  <img src="docs/images/reader-light.png" alt="Liberleaf's Immersive reader: only the text of a document, large and well spaced, with controls for reading aloud, speed, voice and text.">
</picture>

## Mark up

- **Highlight, underline and strike out.** On a scanned page, highlight an area with a box.
- **Notes, text boxes, shapes, lines, arrows and pen.** Text boxes can use most fonts on your computer, in the size, style and color you choose.
- **Comments that work like you expect.** Hover over a highlight to read its comment, click to reply, or give it a status such as accepted, rejected or resolved. A small badge shows which marks have a comment. They're stored the standard way, so other PDF apps can show them.
- **Change marks that are already there.** Drag a shape, line, drawing, note or text box to move it, and resize all of them but notes. Change a mark's color, line and opacity, or a text box's font, size and color. Highlights and underlines stay with their text. Some marks from other apps, such as dashed shapes and many text boxes, can be moved and resized but not recolored, so they don't lose their look. If you type new text into such a text box, it's drawn plainly, and Liberleaf tells you so first.
- **A comments list** that can hide resolved and accepted comments, or show comments only or all markup.
- **Snip.** Copy or save a piece of a page as a picture, plain or with a torn or cut edge, with its source underneath if you like.

## Edit

- **Pages.** Rotate, delete, move and insert, with Undo until you save page changes into the file. Extract, split and combine into new files. Combined files keep their bookmarks.
- **Forms.** Fill them on the page or from a list, and flatten them into a new file so the answers can't be changed as form fields. If the form's font is missing, use one from your computer or a free look-alike. Forms made only with Adobe's older XFA format aren't supported.
- **Compress PDF.** Four picture qualities, from every pixel kept to smallest, and extras you can leave out. See what takes up the space. See what each choice saves, and the exact new size, before you save. Text stays text.
- **Text recognition (OCR), English only for now.** Find, select and copy text on scanned pages, all on your own computer. You can add the text to the file, so other apps and screen readers can use it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/compress-closeup-dark.png">
  <img src="docs/images/compress-closeup-light.png" width="472" alt="Liberleaf's Compress PDF dialog: four picture qualities with what each saves, and the new size before anything is saved.">
</picture>

## Protect

- **True redaction.** Draw boxes or list words. The content is deleted, checked, and saved only as a new file, with a report. If a check fails, nothing is saved. It can remove the same words from the rest of the file's text, and hidden details such as the author. In scans, draw boxes: listing words can miss them there.
- **A sandbox for each tab.** The engines that draw a PDF and read scans are blocked from opening your files, reaching the network or starting programs. You can share one sandbox between tabs to save memory, which keeps your documents less separate.
- **No scripts.** Scripts inside a PDF never run, and links that would start a program are never followed.
- **Link warnings.** See a web link's whole address before it opens, with letters from other alphabets and other tricks pointed out. It can't spot every imitation, so read the site's name yourself. For an email link you see who it's to and the subject, so check for extra recipients in your email app. The warnings are on until you turn them off. You can look up what VirusTotal, Google Safe Browsing or urlscan.io already know about it (they get the address, a fingerprint of it, or only the site's name), or trust a site for good.
- **Antivirus check.** If you turn it on, your antivirus checks each PDF before it opens. It also checks the attachments and scripts inside, even in a password-protected PDF once you unlock it, where an antivirus can't normally look. If it finds something, doesn't answer, or part of the PDF can't be checked, the PDF isn't opened. It may read only part of a large file, and doesn't say so. A short note, which you can turn off, tells you when a PDF was checked as it opened.
- **Safety limits you can change.** Liberleaf limits how much memory a PDF may use, to help stop small harmful files from filling it. If a large file you've opened reaches one of these limits, Liberleaf tells you, and you can usually raise it for that file, or for all files in Settings. Some limits, such as the sandbox's own, are fixed.
- **Passwords.** Open protected files, and save protected copies with AES-256 encryption.
- **Two ways to print.** One sends Windows only pictures of the pages, which is safer for files you don't trust. The other gives sharper print. Either way, you choose the pages, the size on paper, and whether comments and marks, text boxes included, are printed.
- **Your original is safe.** Liberleaf asks the first time it saves into it, and every time pages changed. A crash while saving can't leave you with half a file. If another program changed the file meanwhile, you're told before anything is replaced. If a damaged PDF crashes the drawing engine, your document and unsaved changes stay open.
- **See what protects you.** Help > About shows the sandbox, the PDF engine, text recognition, and whether the antivirus check and update checks are on.

[How Liberleaf keeps you safe](SECURITY-DESIGN.md) explains more, with pictures.

## Make it yours

- **Your layout.** A side rail with named tools, or classic menus. Eight themes, light and dark, one of them high contrast.
- **Find any command** with Ctrl+K.
- **Install it or carry it.** One setup file installs Liberleaf, for you or for everyone, or unpacks a portable copy that runs from its folder. That folder has to be on an NTFS drive, which most USB sticks aren't.
- **A few questions at first start,** all of which you can skip. Liberleaf never makes itself your default PDF app: you choose that in Windows.
- **Updates when you say so.** Checks are off until you turn them on, and an update can't take you back to an older version. Updates start with the first public release. A portable copy is updated by hand.
- **Keyboard and screen readers.** Not everything works with them yet. That's on the [roadmap](ROADMAP.md).
- **Help that works offline.** The user guide and what's new are built in. "Report a problem" shows what would be shared first, and never includes your documents' names.
- **Command-line tool (not in the test builds yet).** Page tools, redaction, compression, search, text in reading order, comments, bookmarks, forms and passwords, for scripts and batch jobs.
