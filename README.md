# Sito DevRomagna

Prototipo del nuovo sito di [DevRomagna](https://www.meetup.com/devromagna/), la developer community della Romagna. Sito statico in [Hugo](https://gohugo.io/), pubblicato su GitHub Pages a ogni push su `main` e ricompilato ogni notte.

Online: https://devromagna.org/

## Aggiungere un evento

Ogni evento è una cartella in `content/eventi/`, chiamata `AAAA-MM-GG-titolo-breve` (solo minuscole, numeri e trattini).

Due modi:

- **Dal feed di Meetup.** Nella tab Actions lancia il workflow "Bozza evento da Meetup": crea le cartelle degli eventi in arrivo che mancano e apre una PR. Controlla città, sede, speaker e abstract prima del merge.
- **A mano.** `hugo new eventi/2026-12-16-titolo-breve/index.md`, poi compila il frontmatter.

Frontmatter (obbligatori solo `title` e `date`):

```yaml
title: "Titolo del talk"
date: 2026-12-16T19:00:00+01:00
speakers:
  - "Nome Cognome"
city: "Faenza"
host: "Azienda o spazio che ci ospita"
meetup_url: "https://www.meetup.com/devromagna/events/..."
abstract: "Due o tre righe sul talk."
slides: "slide.pdf"   # file nella cartella o URL
repo: ""
video: ""
attendees:            # numero di presenti, dopo la serata
```

Fino al giorno della serata la pagina è un annuncio con il bottone di Meetup. Dal giorno dopo diventa il post: mostra le foto della cartella, il testo sotto il frontmatter e i link a slide, repo e video. Lo stato si calcola dalla data, non va scritto.

## Locandine

Per ogni evento in arrivo la pubblicazione genera da sola tre file, nella cartella dell'evento sul sito:

- `locandina-16x9.png` (1920×1080), per la copertina dell'evento su Meetup e su LinkedIn;
- `locandina-quadrata.png` (1080×1080), per il post LinkedIn;
- `locandina.pdf` (A4), per la stampa.

Si scaricano dal bottone "Scarica la locandina" nella pagina dell'evento. Il file scaricato si chiama `devromagna-<cartella dell'evento>.pdf` (e `-16x9.png`, `-quadrata.png`); per un nome diverso aggiungi `nome_locandina: "..."` al frontmatter. Dentro ci sono titolo, speaker, data, ora, sede e città, e un QR code verso la pagina Meetup dell'evento (o del gruppo, se il link manca). Se una riga manca nel file dell'evento, sulla locandina non compare.

Titolo troppo lungo? Si rimpicciolisce da solo; per una versione più corta solo sulla locandina, aggiungi `titolo_locandina: "..."` al frontmatter.

Per provarle in locale prima del push:

```bash
pip install playwright && python -m playwright install chromium   # una volta sola
hugo -d /tmp/sito/out && python3 scripts/locandine.py /tmp/sito/out
open /tmp/sito/out/eventi/<cartella-evento>/
```

La grafica sta in `layouts/eventi/single.locandina.html` e `assets/css/locandina.css`.

## Dopo la serata

Le foto e la locandina si aprono ingrandite in sovrimpressione (frecce e Esc da tastiera).


Nella cartella dell'evento:

- aggiungi le foto (`foto-01.jpg`, `foto-02.jpg`, ...), già ridimensionate a una dimensione ragionevole, meglio sotto 1 MB l'una: Hugo crea le miniature;
- aggiungi le slide come `slide.pdf`, oppure metti il link in `slides`;
- scrivi due righe su com'è andata sotto il frontmatter;
- se vuoi, compila `attendees`.

## Speaker e chi ci ha ospitato

Ogni nome in `speakers` diventa una pagina `/speaker/nome-cognome/` con i suoi talk; l'elenco `/speaker/` è ordinato per ultimo talk. Scrivi il nome sempre allo stesso modo, o finisce su due pagine diverse.

Link e una riga di bio, facoltativi, in `data/speaker.yaml`, con il nome scritto come negli eventi:

```yaml
"Nome Cognome":
  linkedin: "https://www.linkedin.com/in/..."
  sessionize: "https://sessionize.com/..."
  sito: "https://..."
  bio: "Una riga su chi è."
  foto: "img/speaker/nome-cognome.jpg"   # file in assets/img/speaker/
```

La foto (facoltativa) compare nella scheda e nella pagina dello speaker: Hugo la ritaglia in quadrato. Usa una foto fornita dalla persona, o presa dal suo profilo solo con il suo permesso.

Lo stesso vale per chi ci ospita: ogni valore di `host` diventa una pagina `/ospiti/nome/`, e l'elenco `/ospiti/` è ordinato per ultima serata. Sito, LinkedIn e una riga di descrizione, facoltativi, in `data/ospiti.yaml`:

```yaml
"Nome Azienda":
  sito: "https://..."
  linkedin: "https://www.linkedin.com/company/..."
  descrizione: "Una riga su chi sono."
  logo: "img/ospiti/nome.png"   # file in assets/img/ospiti/
```

I loghi sono registrati ma per ora non compaiono: si accendono con `mostra_loghi = true` in `hugo.toml`. Finché è spento, la pagina dell'ospite mostra il numero delle serate al posto del logo.

## Sponsor, media partner, affiliazioni

In `data/partner.yaml`, una voce per partner, con il logo in `static/img/partner/`:

```yaml
- name: "Nome"
  type: sponsor        # sponsor | media-partner | affiliazione
  url: "https://..."
  logo: "img/partner/nome.svg"
```

Un gruppo compare in home solo quando ha almeno una voce.

## In locale

```bash
hugo server            # http://localhost:1313/
bash tests/site.sh     # build di prova e controlli sull'HTML
python3 -m unittest    # test degli script Python
```

Serve Hugo extended alla versione scritta in `.hugo-version`.

## Pubblicazione

Ogni push su `main` compila, prova e pubblica su https://devromagna.org/ con GitHub Actions; lo stesso succede ogni notte. Dominio e HTTPS stanno nelle impostazioni Pages del repo, quindi non serve un file `CNAME`.

Lo staging è https://monte97.github.io/devromagna-sito/ (repo `monte97/devromagna-sito`), con lo stesso codice. Fuori da `devromagna.org` ogni pagina ha `noindex`, così i motori di ricerca vedono solo il sito vero.

## Tornare al sito precedente

Il sito in uso fino al 22/12/2026 è intatto nel branch `master` (tag `sito-precedente-2026-12-22`): non cancellarlo e non farci il merge di `main`. Per rimetterlo online, da admin:

```bash
gh workflow disable deploy.yml -R DevRomagna/devromagna.github.io
gh api -X PUT repos/DevRomagna/devromagna.github.io/pages -f build_type=legacy -f 'source[branch]=master' -f 'source[path]=/'
gh api -X POST repos/DevRomagna/devromagna.github.io/pages/builds
```

Oppure dal sito di GitHub: Settings, Pages, Source "Deploy from a branch", branch `master`, cartella `/`. Il workflow va disattivato, altrimenti continua a girare ogni notte.

Per tornare al sito nuovo: `build_type=workflow` nello stesso comando, poi `gh workflow enable deploy.yml` e `gh workflow run deploy.yml --ref main`.

## Da verificare

`MIGRAZIONE-DA-VERIFICARE.md` elenca i dati della migrazione dal vecchio sito che vanno controllati da un organizzatore.
