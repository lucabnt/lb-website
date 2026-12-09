---
title: "Agente Casa: un agente che segue la ricerca della casa a partire dalle email dei portali"
description: "Un agente open source che legge gli avvisi dei portali immobiliari italiani da un Gmail dedicato, unisce i doppioni, tiene lo storico dei prezzi e dà un punteggio con i tuoi criteri."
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
    alt: "Tre buste di email con una freccia ciascuna che puntano a una casa, su sfondo verde petrolio."
lang: it
locale: it_IT
project:
    repo: lucabnt/agente-trova-casa
    # Ultima release verificata quando la scheda è stata rivista.
    version: 0.2.0
    status: beta
    license: "[MIT](https://github.com/lucabnt/agente-trova-casa/blob/main/LICENSE)"
    what: "Un agente che segue la ricerca della casa a partire dalle email di avviso dei portali immobiliari italiani"
    audience: "Chi cerca casa in Italia e vuole smettere di riguardare gli stessi annunci su quattro portali"
    platforms: [GitHub Actions (nessun server), Python 3.12 per l'installazione in locale]
    changelog: https://github.com/lucabnt/agente-trova-casa/blob/main/CHANGELOG.md
    updates:
        - date: 2026-12-09
          note: "Prima pubblicazione della scheda, con la versione 0.2.0."
---

Agente Casa tiene d'occhio la ricerca della casa al posto tuo. Parte dalle **email di avviso** che i portali immobiliari ti mandano già, le mette in ordine e ti dice cosa merita attenzione: un immobile nuovo, un ribasso, un annuncio tornato online. È pensato per il mercato immobiliare italiano: legge gli avvisi di Immobiliare.it, Idealista, Casa.it e Wikicasa, e criteri, aste e documentazione sono in italiano. Non c'è nessun server da gestire: gira su GitHub Actions, in una copia privata del repository.

{{< progetto >}}

## Perché esiste

Quando cerco casa mi ritrovo sempre con le stesse cose: quattro portali, quattro serie di avvisi, e lo stesso appartamento che compare tre volte, con foto diverse e a volte con prezzi diversi. Controllare tutto a mano è lungo, e a un certo punto smetti di accorgerti di cosa è cambiato.

Ho evitato di scansionare i portali: farlo è fragile, spesso va contro le loro condizioni d'uso e richiederebbe un login. Le email invece ci sono già. Così l'agente legge solo quelle, da un Gmail dedicato, in sola lettura. Il resto, cioè dossier, bozze per le agenzie e report, lo scrive un agente come Claude Code. Le bozze le mandi sempre tu: l'agente non scrive mai ad agenzie o ad altri.

## Cosa fa

- Legge gli avvisi di Immobiliare.it, Idealista, Casa.it e Wikicasa che arrivano a un Gmail dedicato, senza accedere ai portali.
- Riconosce lo stesso immobile pubblicato su portali e agenzie diversi e lo unisce in una sola scheda, con lo storico dei prezzi.
- Segnala nuovi immobili, ribassi, ritorni online e nuovi tentativi d'asta.
- Dà un punteggio con i tuoi criteri, scritti in un file YAML. Il punteggio segue regole fisse e spiega da dove viene, quindi ogni volta puoi capire perché un annuncio sta in alto o in basso.
- Passa i dati a un agente, anche con routine pianificate, che prepara dossier, bozze e report.
- Se vuoi, ti avvisa su Telegram, con i pulsanti 👍 e 👎 e comandi come `/scarta`.

## Provarlo

1. Fai una **copia privata** del repository: i dati della ricerca (indirizzi, prezzi, budget) non devono mai stare in un repository pubblico.
2. Crea un Gmail dedicato e attiva gli avvisi sui portali, poi collega Gmail seguendo la guida.
3. Copia gli esempi di criteri con `agente-casa inizializza` e adattali a quello che cerchi.
4. Avvia il workflow `sync` da **Actions → Run workflow** e guarda i dati comparire.
5. Dai la copia privata al tuo agente come contesto, e chiedigli un dossier.

Il [README](https://github.com/lucabnt/agente-trova-casa#readme) rimanda alla guida passo per passo, con Google Cloud, Telegram e i problemi più frequenti.

## A che punto è

È in beta: il giro completo funziona, ma i limiti sono parecchi. Dalle email mancano spesso classe energetica, spese condominiali e piano, che restano "da verificare", e per le aste manca quasi sempre l'offerta minima. Le email di Immobiliare.it non hanno il link diretto all'annuncio, quindi lì i link non ci sono. Non c'è la distanza dal lavoro, perché le email non portano le coordinate. Un'altra cosa da sapere è che il cron di GitHub non è puntuale e può saltare dei giri: per una cadenza regolare si può farlo partire da cron-job.org. Subito è previsto, ma non c'è ancora. Il README tiene l'elenco aggiornato.

## Come partecipare

Se un parser non riconosce un avviso o ti manca un portale, apri una [issue](https://github.com/lucabnt/agente-trova-casa/issues). Per contribuire, la [guida](https://github.com/lucabnt/agente-trova-casa/blob/main/CONTRIBUTING.md) spiega come si prepara l'ambiente e come si ripuliscono le email di esempio, mentre le vulnerabilità si segnalano in privato, come dice [SECURITY.md](https://github.com/lucabnt/agente-trova-casa/blob/main/SECURITY.md).
