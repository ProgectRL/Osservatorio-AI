# Osservatorio AI

Rassegna di notizie sull'intelligenza artificiale, in italiano, con un occhio di riguardo per
**Anthropic, OpenAI, Gemini (Google), Copilot (Microsoft e GitHub) e Nvidia**.
Sito: **https://progectrl.github.io/Osservatorio-AI/** (installabile come app su telefono e computer).

È il gemello dell'[Osservatorio Geopolitico](https://github.com/ProgectRL/Osservatorio-internazionale):
stessa struttura, stesso funzionamento, fonti e temi dedicati all'AI.

## Come funziona

1. **Ogni ora** GitHub Actions lancia `strumenti/raccogli_feed.py`
   ([flusso](.github/workflows/aggiorna-feed.yml)).
2. Lo script scarica in parallelo i feed RSS elencati in `fonti.json`, pulisce i testi,
   tiene dai siti generalisti solo gli articoli sull'intelligenza artificiale, traduce in
   italiano titoli e anteprime delle fonti straniere e salva tutto in `data/articoli.json`
   (gli ultimi 10 giorni, al massimo 25 articoli per fonte).
3. Il sito (`index.html`, `app.js`, `stile.css`) legge quel file: si apre subito,
   funziona anche offline e non contatta servizi esterni.

## Le fonti

| tipo | cosa sono |
|------|-----------|
| **Annunci ufficiali** | blog e sale stampa di Anthropic, OpenAI, Google (AI, Gemini, DeepMind), Microsoft (AI, Copilot), GitHub (Copilot, changelog), Nvidia |
| **Notizie** | TechCrunch, The Verge, Ars Technica, VentureBeat, The Decoder, Wired, The Register… e le testate italiane (Wired Italia, Il Post, ANSA, Sole 24 Ore, HDblog, DDay, Punto Informatico…) |
| **Analisi** | MIT Technology Review, Simon Willison, Import AI, Interconnects, One Useful Thing, Understanding AI, Stratechery, Agenda Digitale |

In più, una rassegna stampa (Google News, con Bing News di riserva) per ciascuna delle cinque
aziende e una in italiano:
sul sito compare il nome della testata originale.

Anthropic non pubblica un feed RSS: si usa la copia del suo blog mantenuta dal progetto open
source [Olshansk/rss-feeds](https://github.com/Olshansk/rss-feeds).

## Temi

I chip in alto filtrano per tema: **Anthropic**, **OpenAI**, **Gemini e Google**,
**Copilot e Microsoft**, **Nvidia**, e poi Altri laboratori, Chip e data center,
Regole e politica, Sicurezza e rischi, Lavoro e società, Affari e investimenti.

## Aggiungere o togliere una fonte

Modifica `fonti.json` direttamente da GitHub. Ogni fonte ha:

| campo    | significato                                          |
|----------|------------------------------------------------------|
| `nome`   | nome mostrato sul sito                               |
| `url`    | indirizzo del feed RSS (o un elenco di indirizzi da provare in ordine) |
| `lingua` | `it`, `en`… (le lingue diverse da `it` vengono tradotte) |
| `ambito` | `ita` (fonte italiana) o `int` (internazionale)      |
| `tipo`   | `ufficiale`, `notizie` o `analisi`                   |
| `filtra` | `true` per tenere solo gli articoli sull'AI (siti di tecnologia generalisti) |
| `aggregatore` | `true` per le rassegne (Google News, Bing News): si mostra la testata originale |
| `attiva` | `false` per sospendere la fonte senza cancellarla    |

Al salvataggio parte subito un aggiornamento. Nello stesso file ci sono i **temi** e
le parole del **filtro AI** (`filtro_ai`): una parola chiave trova le parole che iniziano
così (`regolament` → regolamento, regolamentazione…), con `=` davanti trova solo la parola
intera (`=gpu`), con `!` davanti la parola intera con le maiuscole esatte (`!AI` trova
"AI" ma non la preposizione "ai").

## Comandi utili

```bash
pip install -r strumenti/requirements.txt
python strumenti/raccogli_feed.py            # raccoglie e traduce
python strumenti/raccogli_feed.py --no-trad  # senza traduzione, per prove veloci
python -m http.server                        # anteprima su http://localhost:8000
```

Per lanciare un aggiornamento a mano: scheda **Actions** → *Aggiorna feed* → *Run workflow*.

## Traduzione

Si usa Google Translate (endpoint pubblico, a lotti). Se non risponde, si ripiega su
MyMemory: per alzarne il limite giornaliero si può aggiungere il segreto
`MYMEMORY_EMAIL` in *Settings → Secrets and variables → Actions*, così l'indirizzo
non compare nel codice.
