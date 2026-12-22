---
title: ".NET Conf 2026 Romagna"
date: 2026-12-16T18:45:00+01:00
abstract: "La prima .NET Conf in Romagna: tre talk da mezz'ora su .NET 11, sul codice LINQ da misurare prima di riscriverlo e sulle resilience pipeline."
meetup_url: "https://www.meetup.com/devromagna/events/317381784/"
speakers:
  - "Nicola Iarocci"
  - "Francesco Montelli"
  - "Alessandro Mengoli"
city: "Faenza"
host: "Fondazione Banca Del Monte E Cassa Di Risparmio Faenza"
address: "Via san Giovanni Bosco, 1"
map_url: "https://www.google.com/maps/search/?api=1&query=44.283570,11.883275"
end: 2026-12-16T21:00:00+01:00
---

Per la prima volta la .NET Conf è arrivata in Romagna, con una serata dedicata all'ecosistema .NET: tre sessioni da 30 minuti, con spazio per domande e confronto con gli speaker.

### .NET 11: non chiamatelo un semplice upgrade

**Nicola Iarocci**, ore 19:00

### Il mio LINQ del 2015 è lento? Misuriamolo prima di riscriverlo

**Francesco Montelli**, ore 19:40

Si parte da una lamentela, «è lento», e da un servizio che assegna le consegne ai mezzi di una flotta con query LINQ scritte come nel 2015. Prima si misura da fuori con k6 e si fissa un obiettivo, poi si prova un'ipotesi alla volta: aggiornare da .NET 8 a .NET 11, riscrivere solo dove conviene, misurare di nuovo.

Il codice è su GitHub: [linq-lento-demo](https://github.com/monte97/linq-lento-demo/tree/net8-net11).

### Dai retry alle resilience pipeline

**Alessandro Mengoli**, ore 20:20

In un sistema distribuito i timeout, gli errori temporanei, i fallimenti transitori e le dipendenze non disponibili sono eventi normali. La differenza la fa il modo in cui scegliamo di reagire: quando ritentare, quando interrompere una chiamata e quando smettere temporaneamente di contattare un servizio.

La sessione mostra come usare `Microsoft.Extensions.Resilience` per costruire resilience pipeline in .NET, combinando retry, timeout e circuit breaker, e quali errori evitare: retry eccessivi, timeout incoerenti e strategie applicate a operazioni che non dovrebbero essere ripetute.
