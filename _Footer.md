<html><head></head><body><p><strong>Multi-split climate control</strong> is a Home Assistant integration for multi-split heat pumps: several indoor units sharing one outdoor unit that can heat or cool, but not both at once. It decides one mode per outdoor unit across every room, and tells each room what it got and why.</p>
<p>This wiki holds the guides. The <a href="https://github.com/paganl/ha-multisplit#readme">README</a> is the reference.</p>
<h2>Guides</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Room-feedback-card">Room feedback card</a></strong> — which rooms hold their heat and which do not: how to read the ranking, what every figure means, and what to check when one looks wrong.</li>
</ul>
<h2>Start here</h2>

I want to… | Go to
-- | --
See what it does | What you get
Know whether it works with my heat pump | Which heat pumps
Install it | Installation
Set it up or change a setting | Configuration
Give each room a weekly schedule | Schedules and away
Find out which rooms lose heat | Room feedback card
Use spare solar power | Solar surplus
Look up an entity or a service | Entities and Services
See what changed in a release | Changelog
See what is planned | Roadmap


<h2>Getting help</h2>
<ul>
<li><strong>Tried it on a make other than Mitsubishi?</strong> <a href="https://github.com/paganl/ha-multisplit/issues/new?template=other-make.yml">Tell us how it went</a>, working or not. It has only been run on Mitsubishi so far, so every report helps.</li>
<li><strong>Something looks wrong?</strong> <a href="https://github.com/paganl/ha-multisplit/issues/new?template=bug.yml">Open an issue</a>. The output of the <code>multisplit.explain</code> action is the most useful thing to include: it shows what the integration believes about each room and why.</li>
</ul>
<h2>Good to know</h2>
<ul>
<li>It starts in <strong>shadow mode</strong>: it works out what it would do and shows you, and commands nothing until you switch it to live.</li>
<li>It is <strong>local</strong>. It talks only to Home Assistant's own climate entities.</li>
<li>It needs <strong>Home Assistant 2026.10 or later</strong>.</li>
</ul></body></html>**Multi-split climate control** is a Home Assistant integration for multi-split heat pumps: several indoor units sharing one outdoor unit that can heat or cool, but not both at once. It decides one mode per outdoor unit across every room, and tells each room what it got and why.

This wiki holds the guides. The [[README](https://github.com/paganl/ha-multisplit#readme)](https://github.com/paganl/ha-multisplit#readme) is the reference.

## Guides

- **[[Room feedback card](https://claude.ai/chat/Room-feedback-card)](Room-feedback-card)** — which rooms hold their heat and which do not: how to read the ranking, what every figure means, and what to check when one looks wrong.

## Start here

| I want to… | Go to |
| --- | --- |
| See what it does | [[What you get](https://github.com/paganl/ha-multisplit#what-you-get)](https://github.com/paganl/ha-multisplit#what-you-get) |
| Know whether it works with my heat pump | [[Which heat pumps](https://github.com/paganl/ha-multisplit#which-heat-pumps)](https://github.com/paganl/ha-multisplit#which-heat-pumps) |
| Install it | [[Installation](https://github.com/paganl/ha-multisplit#installation)](https://github.com/paganl/ha-multisplit#installation) |
| Set it up or change a setting | [[Configuration](https://github.com/paganl/ha-multisplit#configuration)](https://github.com/paganl/ha-multisplit#configuration) |
| Give each room a weekly schedule | [[Schedules and away](https://github.com/paganl/ha-multisplit#schedules-and-away)](https://github.com/paganl/ha-multisplit#schedules-and-away) |
| Find out which rooms lose heat | [[Room feedback card](https://claude.ai/chat/Room-feedback-card)](Room-feedback-card) |
| Use spare solar power | [[Solar surplus](https://github.com/paganl/ha-multisplit#solar-surplus)](https://github.com/paganl/ha-multisplit#solar-surplus) |
| Look up an entity or a service | [[Entities](https://github.com/paganl/ha-multisplit#entities)](https://github.com/paganl/ha-multisplit#entities) and [[Services](https://github.com/paganl/ha-multisplit#services)](https://github.com/paganl/ha-multisplit#services) |
| See what changed in a release | [[Changelog](https://github.com/paganl/ha-multisplit/blob/main/CHANGELOG.md)](https://github.com/paganl/ha-multisplit/blob/main/CHANGELOG.md) |
| See what is planned | [[Roadmap](https://github.com/paganl/ha-multisplit/blob/main/ROADMAP.md)](https://github.com/paganl/ha-multisplit/blob/main/ROADMAP.md) |

## Getting help

- **Tried it on a make other than Mitsubishi?** [[Tell us how it went](https://github.com/paganl/ha-multisplit/issues/new?template=other-make.yml)](https://github.com/paganl/ha-multisplit/issues/new?template=other-make.yml), working or not. It has only been run on Mitsubishi so far, so every report helps.
- **Something looks wrong?** [[Open an issue](https://github.com/paganl/ha-multisplit/issues/new?template=bug.yml)](https://github.com/paganl/ha-multisplit/issues/new?template=bug.yml). The output of the `multisplit.explain` action is the most useful thing to include: it shows what the integration believes about each room and why.

## Good to know

- It starts in **shadow mode**: it works out what it would do and shows you, and commands nothing until you switch it to live.
- It is **local**. It talks only to Home Assistant's own climate entities.
- It needs **Home Assistant 2026.10 or later**.