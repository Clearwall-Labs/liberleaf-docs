# Privacy

Checked against the test build of Dec 26, 2026.

## In short

- **Your documents stay on your computer.** Liberleaf never uploads them.
- **No ads, no account, no tracking.** Liberleaf doesn't collect anything about you or how you use it.

## What goes online

- **Update checks** are off until you turn them on. When they're on, Liberleaf asks GitHub once a day whether there's a new version. It also asks when you click Check for updates. If you accept an update, it's downloaded from GitHub. Like any website, GitHub then sees your internet address.
- **Links** open in your web browser or email app, only when you choose to open them. If you look a link up with a checking service first, that service gets the address.
- **Setup** downloads WebView2 from Microsoft if your PC doesn't have it. Windows 11 comes with it.
- **Web pages from the Help menu,** such as Liberleaf's page on GitHub, open in your browser when you click them. The user guide is built in and works offline.
- **Your antivirus** can check each PDF before it opens, if you turn that on. Liberleaf doesn't send the PDF anywhere itself, but an antivirus may send suspicious files to its maker, as it may with any file on your computer. Liberleaf shows whether Microsoft Defender is set to do that, and where to change it. If it is, Liberleaf asks before turning the check on.

A PDF can't make Liberleaf download or send anything by itself.

## The part that comes from Microsoft

Liberleaf draws its windows with WebView2, a part of Windows made by Microsoft. By itself, WebView2 asks Microsoft for its own settings at each start. **We've switched that off.** When we recorded a start on Dec 26, 2026, with a document open for half a minute, WebView2 asked for nothing online. Liberleaf's own code only goes online for the things listed above.

Windows keeps WebView2 up to date separately, and a new version could behave differently. That's why this is a test we can run again, not a promise about Microsoft's software.

## What stays on your computer

- **Text recognition** runs on your computer.
- **Read aloud** offers only the voices on your computer. Voices that need the internet are left out, because they would send your document's text away.
- **Recent files and open tabs** are remembered only if you say yes. You can clear the list or turn it off in Settings.
- **Your settings,** and the name you choose for comments. That name is saved in the comments you add, so people you send the file to can see it.
