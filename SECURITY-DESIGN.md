# How Liberleaf keeps you safe

What Liberleaf does to protect you and your documents, why, and where its limits are. The pictures show Liberleaf's real interface with made-up documents and results. The two side-by-side comparisons, of redaction and of the antivirus check, are real tests on sample files. To report a problem, see [SECURITY.md](SECURITY.md).

## Three lines of defense

PDFs are complicated, and harmful ones attack the program that opens them.

1. **A sandbox for the riskiest part.** The engine that draws your PDFs (PDFium, also used in Chrome) and the one that reads text in scans (Tesseract) run in a separate program inside a Windows sandbox. It blocks them from opening your files, reaching the network or starting programs.
2. **Memory-safe code for the rest.** Liberleaf's own code also reads the file, for things like links, forms, redaction and saving. That code runs outside the sandbox. It's written in Rust, in a way that rules out the memory mistakes that many attacks on PDF readers rely on. A few of the libraries it uses have small parts without that guarantee. So do three small parts of Liberleaf that talk to Windows and don't interpret the PDF themselves: one starts the sandbox, one prints, and one does small jobs such as opening links, taking dropped files and, if you turn it on, handing the PDF to your antivirus. The code that reads PDFs is tested with damaged and random files.
3. **Your antivirus, if you turn it on.** It checks each PDF before it opens, and [inside locked ones](#your-antivirus-can-check-inside-locked-pdfs) once you unlock them. This one is off until you turn it on in Settings.

Scripts inside a PDF never run: the engine is built without JavaScript, and Liberleaf has no other way to run them.

The sandbox is **Windows only for now**, like the rest of Liberleaf.

One printing choice, Print Native, has Windows read the page's drawing commands outside the sandbox. Liberleaf says so and offers a safer choice.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/about-closeup-dark.png">
  <img src="docs/images/about-closeup-light.png" width="472" alt="Liberleaf's About box showing its safety status: the sandbox, the PDF engine build, OCR on this computer, and the antivirus check and update checks off.">
</picture>

Help > About shows the sandbox, the PDF engine, text recognition, and whether the antivirus check and update checks are on.

## Your antivirus can check inside locked PDFs

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/antivirus-closeup-dark.png">
  <img src="docs/images/antivirus-closeup-light.png" width="736" alt="Liberleaf's Settings: before the antivirus check turns on, it says that Microsoft Defender may send suspicious files to Microsoft, with buttons to turn the check on anyway, open Windows Security, or leave it off.">
</picture>

An antivirus normally checks files as they're opened, but it usually can't look inside a PDF that needs a password to open. If you turn on the check in Settings, Liberleaf asks your antivirus about each PDF before it opens, and about the attachments and scripts inside. For a protected one, it does that once you unlock it. If your antivirus calls something unsafe, Liberleaf gets no answer, or part of the PDF can't be checked, the PDF stays closed. An antivirus may read only part of a large file, and doesn't say so.

It works through a part of Windows made for this. So far we've tested it only with Microsoft Defender. No antivirus finds everything, so this comes on top of the other two lines of defense, not instead of them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/antivirus-proof-dark.png">
  <img src="docs/images/antivirus-proof-light.png" alt="The same harmless test PDF, locked with a password, opened twice in Liberleaf. With the antivirus check on, it stays closed and a message says: Antivirus test.pdf was not opened: your antivirus says it is not safe. With the check off, it opens, and its page says that it is harmless and is not a virus.">
</picture>

This is the real check with Microsoft Defender and a harmless test PDF. Inside is a line of text Microsoft made for testing this kind of check, not a virus. It shows that the check can see inside a locked PDF once you unlock it. It doesn't show that every harmful file would be found.

## Each document is kept apart

Every tab gets its own sandboxed program, and Windows keeps those programs out of each other, so a harmful PDF is kept from reaching your other open documents through it. You can share one to save memory, and Settings says what that would risk.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/worker-per-tab-closeup-dark.png">
  <img src="docs/images/worker-per-tab-closeup-light.png" width="736" alt="Liberleaf's Settings, Advanced page: safety limits on how much one PDF may take up, and a switch, off here, to share one sandboxed worker between tabs, with a plain explanation of what sharing would risk.">
</picture>

## Redaction removes the content, and checks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/redaction-dark.png">
  <img src="docs/images/redaction-light.png" alt="Liberleaf's redaction panel after redacting phone numbers and employee IDs from a staff list: black boxes on the page and the verdict that the redacted content is gone from the copy.">
</picture>

Drawing a black box over text doesn't remove it: it can often be copied straight back out. Liberleaf deletes what's under each box, checks the result, and only then lets you save, always as a new file. Part of the check is done by a second, separate PDF reader.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/redaction-proof-dark.png">
  <img src="docs/images/redaction-proof-light.png" alt="The same staff list redacted two ways, both shown in Microsoft Edge's PDF viewer and looking the same. With black boxes drawn on top, every phone number and employee ID is still in the file. In the copy redacted with Liberleaf, none of them are, while the names it was not asked to remove are still found.">
</picture>

Both copies look the same. With boxes drawn on top, every phone number and ID is still in the file. In Liberleaf's copy they're gone.

**Known limits:**

- Listing words doesn't find words inside pictures, such as scans, or letters drawn as shapes. Draw boxes there.
- Attached files, scripts and hidden layers are removed only if you check their boxes. Words inside an attached file, such as a Word document, may not be found, so remove attachments if you're not sure.
- Repeating patterns and soft masks are less common ways of drawing on a page. Text and pictures in them are removed under a box, and a pattern loses them everywhere it repeats. Liberleaf checks this, but the second reader doesn't. Letters drawn as shapes inside them stay.
- What an embedded font reveals isn't checked.

For anything critical, look over the result yourself.

## Links show where they really go

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/link-warning-closeup-dark.png">
  <img src="docs/images/link-warning-closeup-light.png" width="472" alt="Liberleaf's warning before opening a PDF link that poses as PayPal but goes to a look-alike site. It shows the full address, the real site, and warnings about look-alike letters, the @ trick and an unencrypted address.">
</picture>

A link's text can say anything. This one was written as a PayPal link, but goes to a site whose name only looks like it. For web links, Liberleaf shows the full address and explains the tricks it finds: letters from another alphabet, a fake name before "@", no encryption. It can't spot every imitation, such as a 1 in place of an l, so read the site's name yourself.

## Text recognition never uploads your document

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/ocr-dark.png">
  <img src="docs/images/ocr-light.png" alt="A scanned letter open in Liberleaf with the question: this page is a picture, read the text? It runs on this computer and nothing leaves it.">
</picture>

It runs on your computer, and only when you ask. It reads English only for now.

## Your original isn't changed without asking

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/page-save-closeup-dark.png">
  <img src="docs/images/page-save-closeup-light.png" width="472" alt="Liberleaf asking before it saves page changes into the original file: pages were changed, so saving rewrites the whole file, and it offers to save a copy instead.">
</picture>

Liberleaf asks the first time it saves into your file, and every time pages changed. A crash while saving can't leave you with half a file.

## Passwords, explained honestly

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/protect-closeup-dark.png">
  <img src="docs/images/protect-closeup-light.png" width="472" alt="Liberleaf's dialog for protecting a PDF with a password and choosing what others may do with it.">
</picture>

Liberleaf encrypts with AES-256 and saves a protected copy. The permission boxes are a request to PDF readers, not a lock, and Liberleaf tells you so.

## Updates and online access

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/update-checks-dark.png">
  <img src="docs/images/update-checks-light.png" alt="Liberleaf asking whether to check GitHub for a new version once a day.">
</picture>

Update checks are off until you turn them on. [Privacy](PRIVACY.md) lists everything that can go online.

## What we don't claim

- Liberleaf is in alpha.
- No sandbox is perfect. It makes an attack much harder, not impossible.
- Test builds aren't code-signed yet.
