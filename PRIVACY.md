# Privacy

Checked against the test build of Jan 2, 2027.

## In short

- **Your documents stay on your computer.** Liberleaf never uploads them.
- **No ads, no account, no tracking.** Liberleaf doesn't collect anything about you or how you use it.

## What goes online

- **Update checks** are off until you turn them on. When they're on, Liberleaf asks GitHub whether there's a new version when a window opens, at most once a day. If that fails, which is always the case until the first public release, it asks again the next time a window opens. It also asks when you click Check for updates. If you accept an update, it's downloaded from GitHub. Like any website, GitHub then sees your internet address.
- **Links** open in your web browser or email app, only when you choose to open them. If you look a link up with a checking service first, that service gets the address, a fingerprint of it, or only the site's name.
- **Installing** downloads WebView2 from Microsoft if your PC doesn't have it. Windows 11 comes with it.
- **Web pages from the Help menu,** such as Liberleaf's page on GitHub, open in your browser when you click them. The user guide is built in and works offline. GitHub hosts Liberleaf's website and pages, so it sees your internet address when you visit them.
- **Your antivirus** can check each PDF before it opens, if you turn that on. Liberleaf doesn't send the PDF anywhere itself, but an antivirus may send suspicious files to its maker, as it may with any file on your computer. Liberleaf shows whether Microsoft Defender is set to do that, and where to change it. If it is, Liberleaf asks before turning the check on. If you use another antivirus, look in its own settings. And if Liberleaf can't read its settings when it starts, it asks, before any PDF opens, whether you want the check.

A PDF can't make Liberleaf download or send anything by itself.

## The part that comes from Microsoft

Liberleaf draws its windows with WebView2, a part of Windows made by Microsoft. By itself, WebView2 asks Microsoft for its own settings at each start. **We've switched that off.** When we recorded a start on Dec 26, 2026, with a document open for half a minute, WebView2 asked for nothing online. Liberleaf's own code only goes online for the things listed above.

Windows keeps WebView2 up to date separately, and a new version could behave differently. That's why this is a test we can run again, not a promise about Microsoft's software.

## What stays on your computer

- **Text recognition** runs on your computer.
- **Read aloud** offers only the voices on your computer. Voices that need the internet are left out, because they would send your document's text away.
- **Recent files, open tabs and the last page you read in each file** are remembered only if you say yes. You can clear them or turn this off in Settings. In one rare case a list you cleared can come back: if another program keeps the file that holds the list in use until after Liberleaf closes.
- **Your settings,** the link sites you chose to trust, and the name you choose for comments. That name is saved in the comments you add, so people you send the file to can see it.
- **A report beside each redacted copy.** It lists the checks, never the words you removed.

**Where it's kept:** in Liberleaf's folders under AppData, or in the `data` folder of a portable copy. Help > About shows the exact places. Windows also keeps a small folder and registry entry for the sandbox, even for a portable copy. Uninstalling keeps your settings and lists unless you check the box to delete them, and leaves the sandbox entry.

## If you volunteer as a tester

If you volunteer as a tester by email, we use your address only to write to you about testing. Ask us to delete it at any time.

## Before you share a PDF

Saving normally adds your changes after the file's original contents. That leaves the part of the file that was signed unchanged, but a comment you deleted or a form answer you changed can still be in the file if it was saved there before. Redacting or compressing makes a completely new copy without those leftovers, and saving after changing pages rewrites the file without them. One rare exception: in a PDF tagged for screen readers, the description of a deleted comment can remain. After redacting, compressing, changing pages, adding a password or flattening a form, signatures in the result are no longer valid.
