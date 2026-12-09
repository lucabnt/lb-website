---
title: "Agente Casa: an agent that follows your house hunt from portal alert emails"
description: "An open-source agent that reads Italian property-portal alerts from a dedicated Gmail, merges duplicate listings, keeps the price history and scores each home with your own criteria."
date: 2026-12-09T10:00:00+01:00
lastmod: 2026-12-09
draft: false
series: ["Progetti"]
series_weight: 2
tags: ["software", "open-source"]
author: "lb"
showToc: false
cover:
    image: projects/agente-trova-casa/agente-trova-casa-copertina.webp
    alt: "Three email envelopes, each with an arrow pointing to a house, on a dark teal background."
lang: en
aiTranslated: true
originalLanguage: it
project:
    repo: lucabnt/agente-trova-casa
    # Latest release checked when the page was reviewed.
    version: 0.2.0
    status: beta
    license: "[MIT](https://github.com/lucabnt/agente-trova-casa/blob/main/LICENSE)"
    what: "An agent that follows your house hunt from the alert emails of Italian property portals"
    audience: "Anyone house-hunting in Italy who is tired of rechecking the same listings on four portals"
    platforms: [GitHub Actions (no server), Python 3.12 for a local install]
    changelog: https://github.com/lucabnt/agente-trova-casa/blob/main/CHANGELOG.md
    updates:
        - date: 2026-12-09
          note: "Page first published, for version 0.2.0."
---

Agente Casa keeps an eye on your house hunt for you. It starts from the **alert emails** the property portals already send you, sorts them out and tells you what deserves attention: a new listing, a price drop, a listing that came back online. It is built for the Italian property market: it reads the alerts of Immobiliare.it, Idealista, Casa.it and Wikicasa, and the criteria, the auctions and the documentation are in Italian. There is no server to run: it works on GitHub Actions, in a private copy of the repository.

{{< progetto >}}

## Why it exists

When I look for a house I always end up in the same spot: four portals, four sets of alerts, and the same flat showing up three times, with different photos and sometimes different prices. Checking everything by hand takes long, and at some point you stop noticing what has changed.

I chose not to scrape the portals: it is fragile, it often goes against their terms of use, and it would need a login. The emails are already there. So the agent reads only those, from a dedicated Gmail account, read-only. The rest, meaning dossiers, drafts for the agencies and reports, is written by an agent such as Claude Code. You always send the drafts yourself: the agent never writes to agencies or to anyone else.

## What it does

- It reads the alerts from Immobiliare.it, Idealista, Casa.it and Wikicasa that arrive at a dedicated Gmail account, without logging in to the portals.
- It recognises the same property posted on different portals and agencies and merges it into one card, with its price history.
- It flags new listings, price drops, listings back online and new auction attempts.
- It scores each one with your criteria, written in a YAML file. The score follows fixed rules and explains where it comes from, so you can always see why a listing ranks high or low.
- It passes the data to an agent, scheduled routines included, which prepares dossiers, drafts and reports.
- If you want, it notifies you on Telegram, with 👍 and 👎 buttons and commands such as `/scarta`.

## Try it

1. Make a **private copy** of the repository: the data of your search (addresses, prices, budget) must never sit in a public repository.
2. Create a dedicated Gmail account and turn on alerts on the portals, then connect Gmail by following the guide.
3. Copy the example criteria with `agente-casa inizializza` and adapt them to what you are looking for.
4. Start the `sync` workflow from **Actions → Run workflow** and watch the data appear.
5. Give the private copy to your agent as context and ask it for a dossier.

The [README](https://github.com/lucabnt/agente-trova-casa#readme) links to a step-by-step guide, with Google Cloud, Telegram and the most common problems.

## Where it stands

It is in beta: the full loop works, but the limits are many. The emails often lack energy class, condominium fees and floor, which stay "to be checked", and auctions almost never show the minimum bid. Immobiliare.it emails have no direct link to the listing, so there are no links there. There is no distance from work, because the emails carry no coordinates. Also worth knowing: GitHub's cron is not punctual and can skip runs, so for a regular cadence you can have cron-job.org trigger it. Subito is planned, but not there yet. The README keeps the up-to-date list.

## Get involved

If a parser does not recognise an alert or a portal is missing, open an [issue](https://github.com/lucabnt/agente-trova-casa/issues). To contribute, the [guide](https://github.com/lucabnt/agente-trova-casa/blob/main/CONTRIBUTING.md) explains how to set up the environment and how to sanitise the sample emails, and vulnerabilities are reported privately, as [SECURITY.md](https://github.com/lucabnt/agente-trova-casa/blob/main/SECURITY.md) explains.
