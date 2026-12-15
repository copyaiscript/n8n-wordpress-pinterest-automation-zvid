# 03 - Riešenie problémov

Tento dokument sumarizuje najčastejšie chyby pri nastavovaní a prevádzke automatizácie WordPress -> Zvid.io -> Pinterest a odporúčané riešenia.

## 1. Rýchla diagnostika podľa uzla

| Uzol, kde to spadlo | Typická príčina | Riešenie |
|---|---|---|
| `Get Config` | zlý document ID alebo chýbajúci list `config` | skontrolujte `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` a názov listu |
| `Parse Settings` | chýba povinný parameter v `config` | doplňte kľúč podľa chybovej hlášky |
| `Parse Settings` | chýba aktívna téma v `themes` | nastavte `active = TRUE` aspoň pre jednu tému |
| `Parse Settings` | prázdny list `boards` | skontrolujte hlavičku a riadky listu `boards` |
| `Daily Cap & Date Guard` | prázdne alebo poškodené dáta z NocoDB | skontrolujte, či tabuľka `social_posts` existuje a má správne stĺpce |
| `WP REST Posts` | zlá URL, 404 alebo blokované REST API | otvorte URL ručne v prehliadači a overte HTTP 200 |
| `Normalize & Filter New Posts` | článok nemá `id`, `link` alebo `title` | skontrolujte, či REST API vracia očakávané polia |
| `Deduplicate Against NocoDB` | všetky články sú už v NocoDB | je to normálne, workflow skončí bez nových položiek |
| `AI Pin Content` | 401, 402 alebo timeout OpenRouteru | skontrolujte credential `OpenRouter API` a kredity |
| `Parse & Validate AI JSON` | neplatný JSON alebo porušené limity | pozrite si `errors` a upravte prompt |
| `NocoDB Insert Rendering` | zlé ID base alebo tabuľky, SQLITE_BUSY | skontrolujte placeholder ID a NocoDB |
| `Zvid Submit Image` | 401, 402, 429 alebo neplatná šablóna | skontrolujte credential `Zvid API`, kredity a `zvid_template_id` |
| `Zvid Poll Job` | render nebol dokončený do 6 pokusov | počkajte 30 minút a skontrolujte Zvid |
| `NocoDB Update Ready` | SQLITE_BUSY alebo zlé ID riadku | skontrolujte NocoDB a relačný stĺpec `id` |
| `Buffer Create Pin` | 401, 403, 429 alebo neplatné `channelId` | skontrolujte credential `Buffer GraphQL` a config |
| `Slack Draft Preview` | neplatný channel ID alebo chýbajúce právo | skontrolujte `slack_channel_id` a Slack aplikáciu |
| `Slack Error Alert` | rovnako ako Slack Draft Preview | skontrolujte Slack credential a kanál |

## 2. Chýba povinný parameter v liste config

Chybová hláška:

```text
Chýba povinný parameter v liste config: názov_kľúča
```

Riešenie:

1. Otvorte Google Sheets.
2. Prejdite na list `config`.
3. Nájdite kľúč uvedený za dvojbodkou.
4. Doplňte hodnotu. Ak ide o ID, nahraďte placeholder reálnym ID.
5. Uložte a spustite workflow znova.

Povinné kľúče:

```text
wp_base_url, brand_name, auto_publish, min_publish_date, daily_cap,
max_per_run, openrouter_model, openrouter_temperature,
zvid_template_id, buffer_channel_id, buffer_board_default,
slack_channel_id, system_prompt
```

Pozor: hodnota `REPLACE_WITH_...` sa počíta ako vyplnená, ale nie je platné ID. Použite skutočné ID z príslušnej služby.

## 3. List themes nemá žiadnu aktívnu tému

Chybová hláška:

```text
List themes nemá žiadnu aktívnu tému (active = TRUE)
```

Riešenie:

- skontrolujte, že v liste `themes` je aspoň jeden riadok s `active = TRUE`,
- skontrolujte, že stĺpec sa presne volá `active` a hodnota je veľkými písmenami,
- skontrolujte, že názov listu je presne `themes`.

## 4. WordPress REST API nevracia články

Príznaky:

- HTTP 404,
- prázdne pole,
- chyba `rest_no_route`,
- v odpovedi je HTML namiesto JSONu.

Riešenie:

1. Otvorte v prehliadači:

```text
https://vas-web.sk/wp-json/wp/v2/posts?per_page=1
```

2. Ak vidíte 404, skontrolujte, či je permalink nastavený na `Názov príspevku` a či web nemá blokovaný REST.
3. Ak REST blokuje bezpečnostný plugin, povoľte `/wp-json/wp/v2/posts`.
4. Ak web používa ochranu proti botom, overte, že n8n IP adresa nie je blokovaná.
5. Skontrolujte, že `config.wp_base_url` neobsahuje koncovú lomítko navyše (workflow ho odstráni, ale čistý tvar je `https://vas-web.sk`).

## 5. Články sa nespracujú, hoci sú nové

Skontrolujte:

- `min_publish_date` v `config`: článok musí mať `post.date` rovnaký alebo novší,
- `daily_cap`: ak je v posledných 24 hodinách už dosiahnutý počet `ready` a `published`, workflow skončí,
- `social_posts`: či už článok nemá riadok v stave `ready`, `published` alebo `rendering` mladší ako 30 minút,
- `wp_category_id` a `boards`: či článok nie je mapovaný na neplatný board.

Poznámka: filter zámerne používa `post.date`, nikdy nie `post.modified`. Úprava starého článku preto nikdy nespôsobí nový pin.

## 6. Duplicitné riadky alebo duplicitné piny

Možné príčiny:

- `canonical_url` nemá v NocoDB unique index,
- dva behy bežali súbežne a obišli Anti-Race Guard,
- riadok bol manuálne prepnutý na `failed` alebo `draft`, čím sa odblokoval,
- zmenila sa doména alebo URL článku.

Riešenie:

1. V NocoDB nastavte unique index na `canonical_url`.
2. Skontrolujte, že workflow je len jeden a nebeží v viacerých kópiách.
3. Skontrolujte `platform` a `status` duplicitných riadkov.
4. Ak chcete duplicitu odstrániť, zmažte iba nesprávny riadok a skontrolujte, či pin na Pinterest existuje.

## 7. Zaseknutý stav rendering

Príznak: riadok v `social_posts` má `status = rendering` a od `created_at` ubehlo viac ako 30 minút.

Vysvetlenie: TTL self-healing považuje takýto riadok za expirovaný. Ďalší beh môže článok spracovať znova. Ak chcete riadok vyčistiť manuálne:

1. skontrolujte `workflow_errors` pre daný `canonical_url`,
2. ak Zvid render zjavne neprebehol, prepnite riadok na `failed`,
3. ak chcete článok spracovať znova, nechajte `failed` a spustite beh.

## 8. NocoDB a SQLITE_BUSY

Príznak: chyba `SQLITE_BUSY` alebo `database is locked` pri zápise do NocoDB.

Riešenie:

- workflow už má na všetkých NocoDB uzloch retry 3 pokusy s pauzou 3 sekundy,
- skontrolujte, či NocoDB beží a má dostatok disku,
- znížte `max_per_run` na `1` a `daily_cap` na `1`,
- skontrolujte, či nebežia iné procesy, ktoré intenzívne zapisujú do rovnakej SQLite databázy,
- po obnovení skontrolujte riadky v stave `rendering`.

## 9. Zvid.io chyby

### 9.1 HTTP 401

- neplatný alebo chýbajúci API kľúč v credentials `Zvid API`,
- skontrolujte hlavičku `x-api-key`.

### 9.2 HTTP 402

- nedostatok kreditov,
- dobite kredity v Zvid.io,
- chyba sa zapíše do `workflow_errors` s `is_fatal = true`,
- Slack alert má značku `[ZVID KREDITY / RATE LIMIT]`.

### 9.3 HTTP 429

- rate limit,
- počkajte a znížte `max_per_run`,
- skontrolujte, či nebežia súbežné rendery.

### 9.4 Neplatná šablóna alebo premenné

- skontrolujte, že `zvid_template_id` je ID šablóny typu image 1080 x 1350,
- overte, že šablóna obsahuje všetky premenné: `headline`, `card1_title`, `card1_subtitle`, `card2_title`, `card2_subtitle`, `card1_icon`, `card2_icon`, `bg_type` a farby,
- pred plateným renderom zavolajte `POST /api/render/validate/api-key` (0 kreditov).

### 9.5 Render sa nedokončí do 6 pokusov

- workflow čaká 5 sekúnd medzi pokusmi,
- pri pomalom rendere sa odporúča zvýšiť počet pokusov alebo prejsť na webhook,
- po 30 minútach sa riadok odblokuje vďaka TTL.

## 10. Buffer chyby

### 10.1 HTTP 401 alebo 403

- neplatný alebo expirovaný Buffer API kľúč,
- obnovte credential `Buffer GraphQL`,
- skontrolujte, či má kľúč právo publikovať na Pinterest.

### 10.2 HTTP 429

- prekročený limit Buffer API,
- dočasne nastavte `daily_cap = 1`,
- počkajte a spustite beh znova.

### 10.3 GraphQL mutation error

Buffer môže vrátiť `MutationError` v tele odpovede aj s HTTP 200. Workflow to deteguje cez uzol `Buffer OK?`, ktorý kontroluje existenciu `data.createPost.post.id`.

Časté príčiny:

- neplatné `boardServiceId` v `boards`,
- neplatný `channelId` v `config.buffer_channel_id`,
- obrázok nie je verejne dostupná HTTPS URL,
- Pinterest účet vyžaduje doplnenie boardu alebo oprávnenia.

Riešenie:

1. skontrolujte `workflow_errors`,
2. overte `render_url` v prehliadači,
3. overte `board_service_id` a `buffer_channel_id`,
4. po oprave nastavte riadok `social_posts` na `failed` a spustite workflow znova.

Pozor: `Buffer Create Pin` zámerne nemá retry, aby nevznikli duplicitné piny.

## 11. Slack chyby

Príznaky:

- `channel_not_found`,
- `not_in_channel`,
- `invalid_auth`.

Riešenie:

- skontrolujte `config.slack_channel_id`,
- pozvite Slack aplikáciu do kanála,
- obnovte credential `Slack Alerts`,
- skontrolujte, že Slack kanál nie je archivovaný.

## 12. LLM vracia neplatný JSON

Príznaky v uzle `Parse & Validate AI JSON`:

- `AI nevrátil platný JSON`,
- `Chýba pole ...`,
- `headline má ... znakov`,
- `Texty obsahujú dlhú pomlčku`,
- `Texty obsahujú čechizmus`.

Riešenie:

1. pozrite si pole `errors` a `raw` vo výstupe uzla,
2. znížte `openrouter_temperature` na `0.2` až `0.3`,
3. spresnite `system_prompt` v Google Sheets,
4. skontrolujte, že model je dostupný a má kredity,
5. po oprave spustite `Test Latest WP Post`.

## 13. Rozbitá diakritika na obrázku

Príčina: vybraný font nemá glyfy pre slovenskú diakritiku.

Riešenie:

- použite font s podporou `latin-ext` (napríklad Oswald, Montserrat, Inter, Arial),
- v Zvid šablóne nastavte fallback `Arial Narrow, Arial, sans-serif`,
- otestujte reťazec: `ĽŠČŤŽÝÁÍÉÚÄÔŇĎŔ ľščťžýáíéúäôňďŕ`.

## 14. Obrázok sa nezobrazí v Bufferi

Skontrolujte:

- `render_url` začína na `https://` a je verejne dostupná,
- URL neobsahuje medzery (workflow ich pri Slack náhľade nahrádza za `%20`, Buffer dostane priamu URL z CDN),
- Zvid render je v stave `completed`,
- obrázok je typu PNG alebo JPG.

## 15. Import XLSX do Google Sheets

Ak sa vám po nahratí `pinterest-automation-config-sablona.xlsx` nezobrazia tri listy:

- overte, že ste súbor otvorili cez `Otvoriť v Google Sheets`, nie iba nahrali na Drive,
- skontrolujte, či máte právo upravovať súbor,
- v prípade potreby vytvorte tri listy ručne a skopírujte obsah z CSV súborov `config.csv`, `boards.csv` a `themes.csv`.

## 16. Workflow po importe nemá správne prepojenia

- skontrolujte, že ste importovali celý súbor `workflows/wp-to-pinterest-zvid-nocodb.json`,
- overte, že všetky uzly sú spojené podľa diagramu v README,
- skontrolujte, že ste nepremenovali uzly, na ktoré sa odkazujú výrazy (`Parse Settings`, `Build Social Row`, `Build Failure`, `Zvid Submit Image`, `Check Render State`).

## 17. Kontrolný zoznam pri hlásení chyby

Pri riešení problému si pripravte:

- názov uzla, kde workflow spadol,
- chybovú hlášku z n8n,
- riadok z `workflow_errors`,
- hodnotu `status` a `canonical_url` v `social_posts`,
- či ide o chybu pred alebo po Zvid renderi,
- či bol zapnutý `auto_publish`,
- či sa chyba opakuje pri viacerých článkoch alebo iba pri jednom.
