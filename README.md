<h1>
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-dark-small.svg">
    <source media="(max-width: 600px)" srcset="assets/banner-light-small.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="blood-adblock: trackers stop at a gate with the rule that blocks them, and the rest gets through" src="assets/banner-light.svg" width="800">
  </picture>
</h1>

**An ad and tracker blocker for programs that load web pages**, written in [Blood](https://github.com/anomalyco/blood).
Give it a web address, and it tells you whether to block it and which rule says so. Give it a page, and it tells you what to hide.

[![Tests](https://github.com/Sepinz/blood-adblock/actions/workflows/tests.yml/badge.svg)](https://github.com/Sepinz/blood-adblock/actions/workflows/tests.yml)
[![MIT license](https://img.shields.io/badge/license-MIT-59636e)](LICENSE)
[![Blood 0.0.22](https://img.shields.io/badge/Blood-0.0.22-b3122a)](https://github.com/anomalyco/blood)

- **Uses the lists you know.** It reads [EasyList and EasyPrivacy](https://easylist.to), other lists in the same format, and hosts files.
- **Fast.** It loads 142,000 rules and answers 20,000 requests in under half a second.
- **Private.** It never goes online and never opens your files. Your program hands it text, and it answers.
- **Explains itself.** Every answer names the rule behind it, and it tells you which rules it can't use and why.

## Quick start

Add it to your project:

```sh
blood pkg add github:Sepinz/blood-adblock@v0.2.0 --name adblock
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

## Hide what's left

Blocking an ad can leave an empty box behind. For each page, get the CSS that hides it:

```rust
let page = "https://news.example/story"
let rules = engine.page_rules(page)
// Put `rules.css` in the page before it's drawn.

if rules.general {
    // Lists also hide thousands of common names, so ask only about those the page has.
    let more = engine.css_for(page, ["story", "ad-banner"], ["top-ad"])
}
```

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

## What your program has to do

The blocker only gives answers. Your program acts on them, and some need more than CSS:

| Ask | What you get | What's left to do |
| --- | --- | --- |
| `page_rules(…).css` | CSS for the page | Add it to the page |
| `page_rules(…).procedural` | Selectors that CSS doesn't know, such as `.box:has-text(Sponsored)` | Find and hide them with a script |
| `page_rules(…).scripts` | Names of scripts to run in the page, such as `set` | Supply the scripts and run them |
| `clean(…)` | The address without parameters that follow people, such as `utm_source` | Load that one instead |
| `stand_in(…)` | The name of a harmless file for a blocked request, such as `noopjs` | Supply the file and serve it |
| `policies(…)` | Extra `Content-Security-Policy` headers | Add them to the answer |

Ads that a site serves itself, such as those on YouTube, can only be stopped by such scripts. Lists name them, but this
project doesn't include any, so on its own it doesn't stop YouTube's ads.

Rules with `header`, `replace`, `permissions` or `method`, and those that change a page before it's read, are left out.
`Engine.add` tells you which.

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
| Hiding | `news.example##.ad` `##.ad` `news.example#@#.ad` `#?#` `:style(…)` `:remove()`, and `$elemhide` `$generichide` `$specifichide` in exceptions |
| Scripts | `news.example##+js(set, ads, false)` |
| Changes | `removeparam=` `redirect=` `redirect-rule=` `csp=` |
| Conditions | `!#if` `!#else` `!#endif`, with what you pass to `Engine.set_flags` |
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

Hiding was compared on 18,000 pages, without the selectors that need a script. For 17,936 of them the answers were the
same. On most of the others, EasyList makes an exception that Ghostery's blocker misses. A Chromium browser accepted all
23,996 CSS rules made from the two lists.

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
