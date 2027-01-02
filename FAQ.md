# Questions and answers

## Can I download it?

Not yet. Liberleaf is in alpha and there's no public release.

## Can I help test it?

Yes, please. We're working toward a first public release soon and are looking for volunteer alpha testers on Windows. [Here is how to join](https://clearwall-labs.github.io/testing.html). [Privacy](PRIVACY.md#if-you-volunteer-as-a-tester) says what happens to your address.

## Is it free?

Yes, and it will stay free: no paid version, ads or account.

## Is it open source?

That's the plan. The source is currently private and is planned to go public under the AGPL, a license that lets anyone use, study, change and share it.

## Can a harmful PDF hurt my computer?

Liberleaf makes that much harder: the engines that draw pages and read scans are locked in a sandbox, the rest of Liberleaf's code that reads it is written in memory-safe Rust, and scripts never run. If you turn it on, your antivirus also checks each PDF first. No app can promise it's impossible. [How it works](SECURITY-DESIGN.md).

## Does it work on Mac or Linux?

Not yet. Windows comes first, and we test it on Windows 11 (64-bit Intel or AMD). macOS and Linux are planned.

## Which languages can text recognition read?

English only for now. More are planned.

## Does it upload my documents?

No. Everything, including text recognition and read aloud, happens on your computer. [Privacy](PRIVACY.md) says what can go online.

## Can it edit the text in a PDF?

Not yet, but it's high on the [roadmap](ROADMAP.md). Today you can add text boxes, fill forms, mark up and change pages.

## Can I sign a PDF?

Not yet. Digital signatures are high on the roadmap too.

## Can I trust the redaction?

It deletes the content and checks before you can save, and [the pictures here](SECURITY-DESIGN.md#redaction-removes-the-content-and-checks) show the difference. It's still being tested and has known limits, listed on that page, so look over important files yourself.

## Is it safe to use for important files?

It's still being tested, so keep a backup.

## Is it made with AI?

Mostly, yes. [How AI is used](AI-DISCLOSURE.md) explains what that means.

## How do I report a security problem?

[Privately, on GitHub](SECURITY.md).
