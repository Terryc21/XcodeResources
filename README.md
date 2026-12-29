# XcodeResources

**Reference material for Swift and SwiftUI developers.** Guides and cheat sheets pulled out of a
real shipping iOS/macOS app, put here in case they're useful to someone else.

Nothing to install. Read what's useful, ignore the rest.

---

## Start here

### 🎨 [Colorblind-friendly design](Colorblind_Accessibility_Guide.md)

**The most useful thing in this repo, and the one to read even if you skip everything else.**

About 8% of men can't reliably tell your red from your green. If your app signals "good" with
green and "bad" with red, those users are seeing the same colour twice.

The guide covers what to do instead:

- **Blue / yellow / red** instead of red / green, and why that combination works
- **Triple redundancy** — colour, plus an icon, plus text. Never colour alone.
- Accessible status systems, progress indicators, and icon choices
- WCAG AA contrast requirements, with the actual numbers
- How to test it, and a checklist to work through

Written for any developer, not tied to any one app. There's a [PDF version](ColorBlind%20Guide.pdf)
if you'd rather print it.

> This one comes from need rather than theory: the author is red-green colorblind, and the app
> these rules came from had to work for him first.

---

## Cheat sheets

### 📕 [Xcode & Swift reference guide](Xcode_Swift_Reference_Guide.pdf) · PDF, 180 KB

Terms, SwiftUI modifiers, and examples, aimed at people still building the vocabulary. Useful
when you know what you want the screen to do but not what the thing is called.

### 📗 [SwiftUI & Xcode glossary](Xcode%20Terms%20SwiftUI%20UI%20Glossary.pdf) · PDF, 12 KB

Shorter. Just the terms and what they mean.

---

## Where this comes from

All of it was written while building [Stuffolio](https://stuffolio.app), a Universal app for
iPhone, iPad, and Mac, through real App Store releases. It's here because reference material is
cheap to share and occasionally saves someone an afternoon.

**Corrections welcome**, particularly on the colorblind guide — if something in it is wrong,
outdated, or fails for your kind of colour vision, [say so](https://github.com/Terryc21/XcodeResources/issues).
That guide is the one where being wrong actually costs somebody something.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Also from here

Claude Code skills built alongside the same app:

[**bug-echo**](https://github.com/Terryc21/bug-echo): find the same bug elsewhere after a fix ·
[**bug-prospector**](https://github.com/Terryc21/bug-prospector): hunt for bugs before a release ·
[**workflow-audit**](https://github.com/Terryc21/workflow-audit): trace SwiftUI behaviour ·
[**time-bomb**](https://github.com/Terryc21/time-bomb): Swift code that crashes on aged data ·
[**ui-enhancer**](https://github.com/Terryc21/ui-enhancer): screen-by-screen SwiftUI review ·
[**unforget**](https://github.com/Terryc21/unforget): one file for everything you deferred ·
[**tutorial-creator**](https://github.com/Terryc21/tutorial-creator): lessons from your own code

---

<p>
<a href="https://darkroastcoding.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/dark-roast-coding-logo-dark.png">
  <img src=".github/assets/dark-roast-coding-logo-light.png" width="96" alt="Dark Roast Coding logo">
</picture></a>
</p>

**Terry Nyberg**, [Dark Roast Coding LLC](https://darkroastcoding.com/).

Apache 2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
