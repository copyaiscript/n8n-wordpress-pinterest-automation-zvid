<div align="center">

**🇸🇰 Slovenčina** | [🇬🇧 English](./README.en.md)

</div>

# WordPress → Zvid.io → Pinterest: automatizácia obsahu cez n8n

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![WordPress](https://img.shields.io/badge/WordPress-REST%20API-blue)
![Pinterest](https://img.shields.io/badge/Pinterest-publikovanie-red)
![Zvid.io](https://img.shields.io/badge/Zvid.io-4%3A5%20render-pink)
![NocoDB](https://img.shields.io/badge/NocoDB-stav%20a%20deduplikácia-purple)
![MIT License](https://img.shields.io/badge/licencia-MIT-green)

Plne autonómny publikovací pipeline, ktorý z nových článkov na WordPresse vytvára Pinterest piny s originálnou 4:5 brandovou grafikou. Konfigurácia žije v Google Sheets, stav a deduplikácia v NocoDB, texty pripravuje OpenRouter LLM a render zabezpečuje Zvid.io. Publikovanie na Pinterest boardy cez Buffer GraphQL API dopĺňa Slack alerting.

Ide o otvorenú referenčnú architektúru (blueprint) k prípadovej štúdii na [evolum.sk](https://evolum.sk), poskytovanú bez nároku na bezplatnú podporu.

## Pre koho je blueprint určený

- Pre živnostníkov a malé firmy s blogom na WordPresse, ktoré chcú pravidelnú prítomnosť na Pintereste bez ručnej práce.
- Pre marketingové agentúry a správcov viacerých obsahových webov s dôrazom na opakovateľnosť a nízku údržbu.
- Pre redakcie a obsahové weby, ktoré potrebujú konzistentnú vizuálnu identitu pinov bez závislosti od fotobánk.
- Pre vývojárov a n8n špecialistov, ktorí hľadajú overený vzor pre WordPress, LLM, Zvid.io, NocoDB a Buffer.

## Architektúra

```mermaid
flowchart LR
    WP["WordPress REST API"] --> N8N["n8n pipeline"]
    GS["Google Sheets<br/>Config Plane"] --> N8N
    N8N --> NC["NocoDB<br/>Deduplikácia a stav"]
    N8N --> LLM["OpenRouter LLM"]
    LLM --> N8N
    N8N --> ZVID["Zvid.io<br/>4:5 HTML render"]
    ZVID --> BUF["Buffer GraphQL API"]
    BUF --> PIN["Pinterest"]
    N8N --> SLACK["Slack alerty"]
```

Stručný prehľad vrstiev:

| Vrstva | Nástroj | Zodpovednosť |
|---|---|---|
| Zdroj obsahu | WordPress REST API | verejné články, titulky, obsah, dátumy, kategórie |
| Control Plane | Google Sheets | prompt, boardy, témy, limity a vypínače |
| Stav a deduplikácia | NocoDB | `social_posts` a `workflow_errors` |
| Orchestrácia | n8n | polling, validácia, retry, vetvenie a error handling |
| Texty | OpenRouter LLM | nadpis, karty a Pinterest SEO popis |
| Render | Zvid.io | 4:5 PNG 1080 × 1350 px z HTML šablóny |
| Distribúcia | Buffer GraphQL API | publikovanie na Pinterest board |
| Alerting | Slack | náhľady návrhov a chybové notifikácie |

Detailný diagram vrstiev a dátového toku je v [`docs/01-architektura-a-deduplikacia.md`](docs/01-architektura-a-deduplikacia.md).

## Kľúčové vlastnosti

- **Ochrana proti duplicitám pri úprave článkov:** filter používa `post.date`, nikdy `post.modified`, a deduplikácia kontroluje `wp_post_id` aj striktne normalizovanú `canonical_url`.
- **Dynamická 4:5 grafika:** 1080 × 1350 px v Zvid.io s 5 textovými poľami, 2 ikonami a rotáciou 8 farebných tém bez opakovania rovnakej farby po sebe.
- **Oddelený Control Plane v Google Sheets:** prompt, boardy, farby, denné limity a vypínač `auto_publish` upravíte bez zásahu do n8n.
- **Inteligentné routovanie boardov:** mapovanie podľa WordPress kategórie, custom post type alebo URL cesty na samostatné Pinterest boardy.
- **Samoobnovovacie poistky:** 30-minútový TTL pre zaseknuté rendery, retry pri SQLite zámkoch a zámerná ochrana proti dvojitému odoslaniu mutácie do Bufferu.
- **Pripravené na ďalšie siete:** univerzálna NocoDB schéma so stĺpcom `platform` pre Instagram, LinkedIn alebo iné kanály bez zmeny databázy.

## Životný cyklus pinu v skratke

1. Workflow načíta články z WordPressu a odfiltruje staré alebo upravené kúsky podľa `post.date`.
2. Deduplikácia overí `wp_post_id` a `canonical_url` proti NocoDB.
3. LLM pripraví 9 poľov v JSONe, validátor skontroluje dĺžky aj zákazy a v prípade chyby povolí jeden retry.
4. Zvid.io vykreslí 4:5 kartu, NocoDB prejde cez stavy `rendering`, `ready` a `published` alebo `failed`.
5. Pri `auto_publish = TRUE` pin odíde cez Buffer, inak príde do Slacku náhľad návrhu.

Podrobný stavový automat a pravidlá Edit-Immunity nájdete v [`docs/01-architektura-a-deduplikacia.md`](docs/01-architektura-a-deduplikacia.md).

## Rýchly štart

### Predpoklady

- n8n inštancia s právom vytvárať workflow a credentials.
- Google účet pre Google Sheets.
- NocoDB base s API tokenom.
- OpenRouter API kľúč.
- Zvid.io účet a API kľúč.
- Buffer účet s pripojeným Pinterest kanálom.
- Slack workspace a kanál pre notifikácie.
- WordPress web s verejným REST API na čítanie článkov.

### 5 krokov k prvému behu

1. Nahrajte [`schemas/google-sheets/pinterest-automation-config-sablona.xlsx`](schemas/google-sheets/pinterest-automation-config-sablona.xlsx) do Google Sheets a vyplňte listy `config`, `boards` a `themes`.
2. Vytvorte NocoDB base a dve tabuľky (`social_posts`, `workflow_errors`) podľa [`schemas/nocodb/tables-schema.json`](schemas/nocodb/tables-schema.json).
3. Vytvorte Zvid.io šablónu z [`templates/zvid/template-4x5-brand-card.html`](templates/zvid/template-4x5-brand-card.html) a vložte jej ID do `config.zvid_template_id`.
4. Importujte [`workflows/wp-to-pinterest-zvid-nocodb.json`](workflows/wp-to-pinterest-zvid-nocodb.json), priraďte credentials a nahraďte placeholder ID.
5. Ponechajte `auto_publish = FALSE`, spustite testovací beh a po kontrole prepnite na `TRUE`.

### Bezpečný štart

- Pred prvým behom skontrolujte `auto_publish = FALSE`, `daily_cap = 3`, `max_per_run = 1` a `batch_limit = 1`.
- Nastavte `min_publish_date` na dátum, ktorý zachytí iba články určené na spracovanie.
- Otestujte beh cez trigger `Test Latest WP Post` a skontrolujte riadok v NocoDB aj náhľad v Slaku.
- Publikovanie na produkčný board zapnite až po overení obrázka, textov a routovania boardu.

### Čo skontrolovať po prvom behu

- Riadok v `social_posts` má správny `status`, `theme_id` a `board_service_id`.
- Obrázok z `render_url` má rozmer 1080 × 1350 px a korektnú slovenskú diakritiku.
- V Slaku dorazil náhľad alebo chybový alert podľa nastavenia `auto_publish`.
- Tabuľka `workflow_errors` je prázdna alebo obsahuje iba očakávané testovacie chyby.

## Obsah repozitára a dokumentácia

| Súbor alebo priečinok | Obsah |
|---|---|
| [`workflows/wp-to-pinterest-zvid-nocodb.json`](workflows/wp-to-pinterest-zvid-nocodb.json) | Univerzálny n8n workflow pripravený na import |
| [`schemas/google-sheets/config.csv`](schemas/google-sheets/config.csv) | Konfiguračné kľúče a hodnoty |
| [`schemas/google-sheets/boards.csv`](schemas/google-sheets/boards.csv) | Mapovanie kategórií a CPT na Pinterest boardy |
| [`schemas/google-sheets/themes.csv`](schemas/google-sheets/themes.csv) | 8 farebných tém pozadia a kariet |
| [`schemas/google-sheets/pinterest-automation-config-sablona.xlsx`](schemas/google-sheets/pinterest-automation-config-sablona.xlsx) | Hotová `.xlsx` šablóna na 1-klik import do Google Sheets |
| [`schemas/nocodb/tables-schema.json`](schemas/nocodb/tables-schema.json) | Definícia tabuliek `social_posts` a `workflow_errors` |
| [`templates/zvid/template-4x5-brand-card.html`](templates/zvid/template-4x5-brand-card.html) | Čistá 1080 × 1350 HTML/CSS šablóna |
| [`templates/zvid/icons-library.json`](templates/zvid/icons-library.json) | Knižnica 8 inline SVG ikon |
| [`templates/zvid/sample-render-payload.json`](templates/zvid/sample-render-payload.json) | Vzorový payload pre Zvid.io render API |
| [`docs/01-architektura-a-deduplikacia.md`](docs/01-architektura-a-deduplikacia.md) | Architektúra, Control Plane vs. Data Plane, Edit-Immunity a stavový automat NocoDB |
| [`docs/02-google-sheets-a-nocodb-schemy.md`](docs/02-google-sheets-a-nocodb-schemy.md) | Kompletná referenčná príručka listov `config`, `boards`, `themes` a NocoDB schémy |
| [`docs/03-zvid-sablona-a-temy.md`](docs/03-zvid-sablona-a-temy.md) | Anatómia 4:5 šablóny, 5 textových polí, SVG ikony a rotácia 8 tém |
| [`docs/04-nasadenie-krok-za-krokom.md`](docs/04-nasadenie-krok-za-krokom.md) | Detailné nasadenie od Google Sheets po Go-Live a backfill archívu |
| [`docs/05-prompt-engineering-a-riesenie-problemov.md`](docs/05-prompt-engineering-a-riesenie-problemov.md) | Pinterest SEO, retry logika, ochrana SQLite, náklady a troubleshooting |
| [`README.en.md`](README.en.md) | Anglická verzia prehľadu |
| [`LICENSE`](LICENSE) | Licencia MIT |

## Časté otázky

**Prečo nepoužívate WordPress webhooky?**
Polling cez REST API je odolný proti úpravám starých článkov aj proti hromadným importom. Podrobnosti sú v [`docs/01-architektura-a-deduplikacia.md`](docs/01-architektura-a-deduplikacia.md).

**Kde zmením prompt alebo denný limit?**
V Google Sheets v liste `config`. Workflow ho načíta pri každom behu bez zásahu do n8n. Referencia je v [`docs/02-google-sheets-a-nocodb-schemy.md`](docs/02-google-sheets-a-nocodb-schemy.md).

**Ako pridám ďalšiu farbu alebo typ pozadia?**
Pridajte riadok do listu `themes` s `active = TRUE`. Algoritmus rotácie ho automaticky zaradí do cyklu. Detaily sú v [`docs/03-zvid-sablona-a-temy.md`](docs/03-zvid-sablona-a-temy.md).

**Čo sa stane, keď Zvid.io zlyhá?**
Riadok sa zapíše do `workflow_errors`, `social_posts` prejde na `failed` a príde Slack alert. Zaseknutý `rendering` po 30 minútach odblokuje TTL self-healing.

**Ako nasadím starší archív článkov?**
Vedomým posunom `min_publish_date` dozadu pri konzervatívnych limitoch. Postup vrátane rollbacku je v [`docs/04-nasadenie-krok-za-krokom.md`](docs/04-nasadenie-krok-za-krokom.md).

**Aké sú orientačné náklady na 100 pinov?**
Približne 100 platených Zvid.io renderov a 100 až 200 krátkych LLM volaní. Rozpis a úsporné tipy sú v [`docs/05-prompt-engineering-a-riesenie-problemov.md`](docs/05-prompt-engineering-a-riesenie-problemov.md).

**Kde nájdem riešenie konkrétnej chyby?**
V sekcii troubleshooting v [`docs/05-prompt-engineering-a-riesenie-problemov.md`](docs/05-prompt-engineering-a-riesenie-problemov.md), vrátane chýb Google Sheets, NocoDB, Zvid.io, Bufferu a Slacku.

## Implementácia na kľúč a kontakt

Ak nechcete riešiť nasadenie vlastnými silami a chcete podobnú obsahovú automatizáciu alebo moderný WordPress web na mieru pre vašu firmu, agentúru či obsahový web, kontaktujte ma cez [evolum.sk/kontakt](https://evolum.sk/kontakt).

## Licencia

Tento projekt je licencovaný pod licenciou MIT. Viac v súbore [`LICENSE`](LICENSE).
