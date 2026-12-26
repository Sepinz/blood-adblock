<h1>
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-small.svg">
    <source media="(max-width: 600px)" srcset="assets/banner-light-small.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="blood-adblock: trackers stop at a gate with the rule that blocks them, and the rest gets through" src="assets/banner-light.svg" width="800">
  </picture>
</h1>

**An ad and tracker blocker for programs that load web pages**, written in [Blood](https://github.com/anomalyco/blood).
Give it a web address, and it tells you whether to block it and which rule says so.

[![Tests](https://github.com/Sepinz/blood-adblock/actions/workflows/tests.yml/badge.svg)](https://github.com/Sepinz/blood-adblock/actions/workflows/tests.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-59636e)](LICENSE)
[![Blood 0.0.22](https://img.shields.io/badge/Blood-0.0.22-b3122a)](https://github.com/anomalyco/blood)

- **Uses the lists you know.** It reads [EasyList and EasyPrivacy](https://easylist.to), other lists in the same format, and hosts files.
- **Fast.** It loads 117,000 rules and answers 20,000 requests in under half a second.
- **Private.** It never goes online and never opens your files. Your program hands it text, and it answers.
- **Explains itself.** Every answer names the rule behind it, and it tells you which rules it can't use and why.

## Quick start

Add it to your project:

```sh
blood pkg add github:Sepinz/blood-adblock@v0.1.0 --name adblock
```

Load a list, then ask about each request:

```rust
let engine = adblock.Engine.new()
let report = engine.add("||ads.example^\n@@||ads.example/player.js")

match engine.check("https://ads.example/banner.js", "https://news.example/", .Script) {
    .Allowed => {}                // no rule is about it
    .Blocked { rule } => {}       // "||ads.example^" blocks it
    .Excepted { rule, by } => {}  // `rule` would block it, but `by` makes an exception
}
```

`check` takes the address, the page that asks for it and what kind of thing it is.

## Try it without writing code

`blockcheck` answers from the command line. Clone this repository, download the lists, and ask:

```sh
blood pkg fetch
blood build blockcheck.main -o blockcheck
./blockcheck --list easylist.txt --list easyprivacy.txt --page https://news.example \
  https://static.criteo.net/js/ld/ld.js https://news.example/photo.jpg
```

```
BLOCKED  https://static.criteo.net/js/ld/ld.js
         by ||criteo.net^$third-party
allowed  https://news.example/photo.jpg
```

Run `./blockcheck --help` for the rest.

## What it can't do

- **Hide what's left on the page.** Rules such as `news.example##.ad` are counted but not used, so an empty box can stay where an ad was.
- **Stop ads a site serves itself**, such as those on YouTube. Blocking addresses isn't enough for that.
- **Change requests or pages.** Rules with `csp`, `removeparam`, `redirect-rule` or `header` are left out. Rules with `redirect` or `rewrite` block, without a stand-in file.
- **Follow conditions in a list.** Rules between `!#if` and `!#endif` are left out.

> [!NOTE]
> This project is new, and Blood is pre-alpha: a new compiler version can break it.

## Good to know

<details>
<summary><b>Which rules it understands</b></summary>

| Part | Examples |
| --- | --- |
| Addresses | `\|\|ads.example^` `/banner/*/ad.` `\|https://ads.` `ad.js\|` `/ad[0-9]+/` |
| Exceptions | `@@\|\|ads.example/player.js`, or `@@\|\|news.example^$document` for a whole page |
| Kinds | `script` `image` `stylesheet` `font` `media` `object` `xmlhttprequest` `subdocument` `ping` `websocket` `webrtc` `popup` `document` `other` `all`, and `~` for all but one |
| Who asks | `third-party` `~third-party` `domain=news.example\|~sport.news.example` `domain=news.*` |
| Which site | `to=` `denyallow=` |
| Priority | `important` `badfilter` `match-case` |
| Hosts files | `0.0.0.0 ads.example` |

As in Adblock Plus, a rule only covers opening a page or a popup if it says so. A name by itself, such as `ads.example`,
matches anywhere in an address, so write `||ads.example^` for a site.

</details>

<details>
<summary><b>Telling sites apart exactly</b></summary>

Some rules only apply when one site loads something from another. `Engine.new()` knows the most common shared endings,
such as `.co.uk`. For all of them, pass in the [Public Suffix List](https://publicsuffix.org/list/):

```rust
let engine = adblock.Engine.with_suffixes(adblock.Suffixes.parse(text))
```

</details>

<details>
<summary><b>How it's tested</b></summary>

It was compared with [Ghostery's blocker](https://github.com/ghostery/adblocker) on 100,000 made-up requests, using
EasyList and EasyPrivacy from 26 December 2026. The answers differed for
29 of them, because Ghostery's blocker skips some rules or reads them differently. Another 669 were about opening a page,
which it also blocks when the rule doesn't name pages.

The tests also build random rules and addresses, and check that the fast lookup finds what trying every rule finds.
Others try to slow it down or dodge it, with addresses up to 200,000 characters long.

```sh
blood test
```

</details>

<details>
<summary><b>Where to get lists</b></summary>

No lists are included. Get EasyList and EasyPrivacy from [easylist.to](https://easylist.to), and check their licences
before you ship them with your program.

</details>

## Contributing

Found an address that gets the wrong answer? [Open an issue](https://github.com/Sepinz/blood-adblock/issues) with the
address, the page and the list. Code is welcome too: add a test that fails without your change.

## License

[MIT](LICENSE)
