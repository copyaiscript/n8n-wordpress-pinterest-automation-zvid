# 05 - Prompt engineering, Pinterest SEO a riešenie problémov

Tento dokument vysvetľuje štruktúru systémového promptu, pravidlá pre tvorbu `pin_title` a `pin_description` a spôsob, akým workflow validuje výstup jazykového modelu.

## 1. Kde prompt žije

Systémový prompt je uložený v Google Sheets v liste `config`, v riadku s kľúčom `system_prompt`. Workflow ho načíta uzlom `Get Config` a v uzle `Parse Settings` skontroluje, že nie je prázdny.

Do OpenRouteru sa posiela v uzle `Build AI Request` ako prvá správa:

```json
{
  "model": "deepseek/deepseek-v4.1-flash",
  "temperature": 0.4,
  "messages": [
    { "role": "system", "content": "<config.system_prompt>" },
    { "role": "user", "content": "<userMsg>" }
  ],
  "response_format": { "type": "json_object" }
}
```

Model a teplota sa tiež čítajú z `config.openrouter_model` a `config.openrouter_temperature`.

## 2. Štruktúra používateľskej správy

Používateľská správa je v uzle `Build AI Request` poskladaná takto:

```text
H1 NADPIS ČLÁNKU (HLAVNÁ TÉMA, KTOREJ SA MUSÍ DRŽAŤ HEADLINE): <wp_title>
TYP OBSAHU: <clanok | studia | terminologia>
KATEGÓRIA: <wp_category>

ÚVOD A ŠTRUKTÚRA ČLÁNKU (H2 PODNADPISY + TEXT):
H2 PODNADPISY (OSNOVA):
1. <h2 podnadpis 1>
2. <h2 podnadpis 2>
...

TEXT (prvých 2400 znakov):
<stripHtml(content.rendered) skrátené na 2400 znakov>
```

Prečo je vstupe aj H2 osnova:

- model vidí štruktúru článku, nielen úvod,
- karty vedia presnejšie vystihnúť dva hlavné piliere článku,
- znižuje sa riziko, že model vytiahne okrajový detail z jedného odseku.

## 3. Výstupný formát

Model musí vrátiť výhradne čistý JSON objekt s týmito 9 kľúčmi:

```json
{
  "headline": "...",
  "card1_title": "...",
  "card1_subtitle": "...",
  "card2_title": "...",
  "card2_subtitle": "...",
  "card1_icon": "...",
  "card2_icon": "...",
  "pin_title": "...",
  "pin_description": "..."
}
```

Bez markdown blokov, bez komentárov a bez textu okolo JSONu.

## 4. Zlaté pravidlo pre headline

`headline` je najdôležitejšie pole celej grafiky. Musí spĺňať:

- **24 až 44 znakov** vrátane hviezdičiek,
- **musí priamo vystihovať hlavnú tému z H1 nadpisu článku**,
- **žiadna dvojbodka** v štýle `N8N A GDPR: NIEČO...`,
- **1 až 2 zvýraznené vecné slová** v tvare `*SLOVO*`,
- zvýrazňovať sa nemajú abstraktné slová ako `*ZÁRUKA*`, `*SPÔSOB*`, `*RIEŠENIE*` ani predložky a spojky.

Príklady:

```text
H1: Bezpečnosť a GDPR v n8n: Ako chrániť firemné a zákaznícke dáta pri automatizácii
headline: AKO CHRÁNIŤ *FIREMNÉ DÁTA* V *N8N* PODĽA GDPR?

H1: WordPress a n8n: automatizácia dopytov a objednávok
headline: *DOPYTY* A *OBJEDNÁVKY* Z WEBU BEZ PREPISOVANIA
```

Hviezdičky sa v Zvid.io šablóne prevedú na zvýrazňujúci box. Ak model vráti nepárny počet hviezdičiek alebo viac ako 2 zvýraznené bloky, validátor to opraví.

## 5. Logika dvoch kariet

Karty sa nevyberajú náhodne. Prompt rozlišuje typ obsahu:

| Situácia | Karta 1 | Karta 2 |
|---|---|---|
| návod alebo checklist | prvý kľúčový pilier | druhý kľúčový pilier |
| porovnanie dvoch prístupov | možnosť A a jej dopad | možnosť B a jej prínos |
| riešenie problému | hlavná brzda alebo chyba | konkrétne riešenie a výsledok |
| `CONTENT_TYPE = studia` | východiskový stav klienta | zásah značky a výsledok |
| `CONTENT_TYPE = terminologia` | čo pojem znamená ľudskou rečou | na čo si dať pozor na vlastnom webe |

Limity:

| Pole | Rozsah | Vizuál |
|---|---|---|
| `card1_title` | 12 až 24 znakov | nadpis karty, Montserrat 700 36 px |
| `card1_subtitle` | 30 až 56 znakov | podtext karty, Inter 600 26 px |
| `card2_title` | 12 až 24 znakov | nadpis karty |
| `card2_subtitle` | 30 až 56 znakov | podtext karty |

Podtexty majú byť konkrétne fakty z článku, nie všeobecné frázy. Prompt necháva modelu vybrať dvojicu kariet, ktorá najpresnejšie zhŕňa jadro H1.

## 6. Ikony

Povolená množina 8 ikon:

```text
x-grid, lock, bolt, chart, check, gear, search, layers
```

Význam ikon:

- `x-grid` - problém, obmedzenie, nesprávny prístup
- `lock` - vlastníctvo, bezpečnosť, ochrana
- `bolt` - rýchlosť, automatizácia
- `chart` - rast, dáta, výsledok
- `check` - riešenie, správny postup
- `gear` - technológia, nastavenie, proces
- `search` - SEO, vyhľadávanie, objaviteľnosť
- `layers` - štruktúra, vrstvy, systém

Ak model vráti inú hodnotu, validátor ju nahradí fallbackom `x-grid` pre kartu 1 a `bolt` pre kartu 2.

## 7. Pinterest SEO: pin_title

`pin_title` má mať 42 až 65 znakov. Hlavná vyhľadávacia fráza musí byť v **prvých 40 znakoch**.

Prečo prvých 40 znakov:

- Pinterest zobrazuje titulok pinu v náhľadoch a vo výsledkoch vyhľadávania skrátený,
- algoritmus prikladá väčšiu váhu začiatku titulku,
- používateľ musí hneď pochopiť, o čom pin je, aj keď sa zvyšok titulku oreže.

Pravidlá:

- bez emoji,
- bez ALL CAPS,
- bez clickbaitu,
- prirodzená slovenčina,
- hlavné kľúčové slovo na začiatku.

Príklad dobrého titulku:

```text
Automatizácia WordPress a n8n: ako ušetriť čas pri článkoch
```

Prvých 40 znakov obsahuje kľúčové slová `Automatizácia WordPress a n8n`.

## 8. Pinterest SEO: pin_description

`pin_description` má mať 200 až 260 znakov (validátor prijíma 170 až 285). Musí mať 3-dielnu štruktúru:

1. **Konkrétny prínos s hlavným kľúčovým slovom.** Čitateľ hneď vie, čo získa.
2. **Jeden až dva súvisiace pojmy z praxe.** Rozširujú dosah na podobné vyhľadávania.
3. **Krátka prirodzená výzva na preklik.**

Zakázané frázy:

```text
V článku zistíte...
Zistite, ako...
```

Pravidlá pre hashtagy:

- predvolene 0 hashtagov,
- výnimočne maximum 1 odborný hashtag na úplný koniec,
- hashtag nesmie obsahovať diakritiku.

Ďalšie pravidlá:

- žiadne emoji,
- žiadna URL,
- žiadne dlhé pomlčky,
- žiadne čechizmy,
- fakty iba z článku.

## 9. Validátor v n8n

Validátor je v uzloch `Parse & Validate AI JSON` a `Parse Retry AI JSON`. Poradie krokov:

1. `repairJSON()`:
   - odstráni BOM a markdown fences,
   - vyberie podreťazec od prvého `{` po posledný `}`,
   - opraví typografické úvodzovky mimo reťazcov,
   - odstráni trailing čiarky pred `}` a `]`.
2. `JSON.parse()` a kontrola, že ide o objekt.
3. Sanitizácia a skrátenie na hranici slova:

| Pole | Limit | Validátor |
|---|---|---|
| `headline` | 24 až 44 | kontrola minimálnej a maximálnej dĺžky |
| `card1_title`, `card2_title` | 12 až 24 | skrátenie na 24, kontrola minima |
| `card1_subtitle`, `card2_subtitle` | 30 až 56 | skrátenie na 56, kontrola minima |
| `pin_title` | 42 až 65 | skrátenie na 65, kontrola minima |
| `pin_description` | 200 až 260 | skrátenie na 285, kontrola 170 až 285 |

4. Kontrola, že `headline` obsahuje aspoň jedno `*zvýraznené*` slovo.
5. Kontrola zákazu dlhých pomlčiek a čechizmov.
6. Kontrola zakázaných AI otváračov v `pin_description`.
7. Kontrola ikon a fallback.
8. Pri chybe sa spustí `AI Retry` s chybovou správou a rovnakou teplotou.
9. Pri druhom zlyhaní sa zapíše `Build Failure`, `workflow_errors` a Slack alert. Zvid render sa nespustí.

## 10. Ako prompt ladeniť

Odporúčaný postup pri ladení:

1. nastavte `auto_publish = FALSE`,
2. použite `Test Latest WP Post` na jednom článku,
3. pozrite si výstup `Parse & Validate AI JSON`: `ok`, `errors`, `parsed`,
4. ak je `ok: false`, prečítajte si `errors` a upravte prompt,
5. porovnajte `pin_title` a `pin_description` s pravidlami vyššie,
6. znížte `openrouter_temperature` na `0.2` až `0.3`, ak JSON často zlyháva,
7. po odladení vráťte teplotu na `0.4`.

## 11. Časté chyby v prompte

| Príznak | Príčina | Riešenie |
|---|---|---|
| `headline` má menej ako 24 znakov | model použil príliš krátky titulok | zdôraznite minimálnu dĺžku a uveďte príklady |
| `headline` má viac ako 44 znakov | model pridal podtitulok | zdôraznite zákaz dvojbodky a skrátenie |
| chýba `*zvýraznenie*` | model zabudol hviezdičky | pridajte príklad so zvýraznením |
| čechizmy | model skĺzol do češtiny | zdôraznite slovenský jazyk a zoznam zakázaných slov |
| dlhá pomlčka | model použil typografickú pomlčku | zdôraznite zákaz pomlčiek a použite čiarku alebo dvojbodku |
| príliš dlhý `pin_description` | model ignoroval limit | zvýraznite limit 200 až 260 znakov |
| hashtagy s diakritikou | model použil `#SEO` so slovenským znakom | zdôraznite, že hashtag má byť bez diakritiky |

## 12. Ukážka validného výstupu

```json
{
  "headline": "AKO CHRÁNIŤ *FIREMNÉ DÁTA* V *N8N* PODĽA GDPR?",
  "card1_title": "DÁTA A PRÍSTUPY",
  "card1_subtitle": "SERVERY V EÚ, OBMEDZENÉ LOGY A PRÍSTUPOVÉ PRÁVA.",
  "card2_title": "ŠIFROVANIE A DPA",
  "card2_subtitle": "ŠIFROVANÉ API KĽÚČE A ZMLUVY S DODÁVATEĽMI.",
  "card1_icon": "lock",
  "card2_icon": "check",
  "pin_title": "Bezpečnosť a GDPR v n8n: ochrana firemných dát",
  "pin_description": "Ako chrániť firemné a zákaznícke dáta pri automatizácii v n8n. Servery v EÚ, obmedzené logy, šifrované API kľúče a DPA zmluvy s dodávateľmi. Pozrite si praktický checklist ešte dnes."
}
```

Tento výstup spĺňa všetky limity, má slovenskú diakritiku, žiadne čechizmy, žiadne dlhé pomlčky a hlavnú frázu na začiatku `pin_title`.


---

# Riešenie problémov podľa uzlov a služieb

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


---

## 10. Error handling, ochrana SQLite a prevádzkové náklady

### 10.1 Retry pravidlá

Workflow rozlišuje tri kategórie volaní:

| Uzol | Retry | Čakanie | Chybový výstup | Poznámka |
|---|---|---|---|---|
| `WP REST Posts` | 2 pokusy | 2 s | `Build Failure` | timeout 30 s |
| `AI Pin Content` | 2 pokusy | 2 s | `Build Failure` | timeout 60 s, JSON validácia |
| `AI Retry` | 2 pokusy | 2 s | `Build Failure` | jeden opravný pokus |
| `Zvid Submit Image` | 2 pokusy | 3 s | `Classify Zvid Error` | timeout 60 s |
| `Zvid Poll Job` | 2 pokusy | 2 s | `Classify Zvid Error` | timeout 30 s |
| `Buffer Create Pin` | **žiadny retry** | - | `Classify Buffer Error` | mutácia, riziko duplicity |
| Google Sheets uzly | bez retry | - | štandardný error | čítanie konfigurácie |
| Slack uzly | bez retry | - | štandardný error | notifikácie |

### 10.2 Ochrana databázy NocoDB na SQLite

Sebahostovaná NocoDB často beží na SQLite. Pri súbežných zápisoch môže vrátiť chybu `SQLITE_BUSY` alebo `database is locked`. Workflow to rieši dvoma spôsobmi:

1. **Retry na všetkých NocoDB uzloch.** Všetky NocoDB uzly majú `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 3000`. Pri prechodnom uzamknutí databázy to zvyčajne stačí.
2. **Sekvenčné spracovanie.** `Loop Over Items` má `batchSize = 1`, takže workflow nezapisuje viacero riadkov súbežne. Tým sa výrazne znižuje pravdepodobnosť kolízie.

NocoDB uzly s `alwaysOutputData: true` pri čítaní (`NocoDB Load State`, `NocoDB Load Last Theme`, `NocoDB Reload Before Insert`) zabezpečia, že prázdny výsledok nespôsobí pád vetvy.

Ak by napriek tomu SQLite zamrzla:

- skontrolujte, či nie je spustených viac inštancií workflowu súčasne,
- skontrolujte zdravie NocoDB kontajnera a jeho disk,
- dočasne znížte `max_per_run` na `1` a `daily_cap` na `1`,
- po obnovení NocoDB skontrolujte riadky v stave `rendering`.

### 10.3 Detekcia Zvid limitov: 402 a 429

Uzol `Classify Zvid Error` zachytí chybové odpovede zo `Zvid Submit Image` a `Zvid Poll Job`. Ak HTTP kód je `402` (nedostatok kreditov) alebo `429` (rate limit):

- nastaví `is_fatal = true`,
- nastaví `is_zvid_limit = true`,
- Slack alert dostane značku `[ZVID KREDITY / RATE LIMIT]`,
- `social_posts` sa prepne na `status = failed`,
- zápis sa uloží do `workflow_errors`.

Tieto chyby sa **automaticky neretryujú dohromady**. Retry na úrovni HTTP uzla rieši iba krátkodobé zlyhania, nie vyčerpané kredity.

### 10.4 Zámerný zákaz retry na Buffer mutácii

`Buffer Create Pin` je GraphQL mutácia `createPost`. Ak by sa mutácia vykonala dvakrát, na Pinterest by mohli vzniknúť dva rovnaké piny. Preto má uzol:

- `retryOnFail: false`,
- `onError: continueErrorOutput`,
- chybový výstup do `Classify Buffer Error`.

Ak Buffer vráti chybu, workflow pin **znovu neposiela**. Namiesto toho:

1. zapíše chybu do `workflow_errors`,
2. prepne riadok `social_posts` na `failed`,
3. pošle Slack alert,
4. človek rozhodne, či pin chýba a či ho treba doplniť ručne.

Pri HTTP 401, 403, 429 je chyba označená ako `is_fatal = true`, pretože ide o problém s autorizáciou alebo limitom API, ktorý sa opakovaním nevyrieši.

### 10.5 Zvid render a polling

Po odoslaní renderu workflow čaká 5 sekúnd a potom polluje `GET /api/jobs/{jobId}`. Maximálny počet pokusov je 6. Render je úspešný, keď:

- `status` je `completed`,
- `result.url` alebo `url` začína na `https://cdn.zvid.io/`.

Ak sa render nedokončí do 6 pokusov, workflow zapíše chybu, nastaví `failed` a pošle Slack alert. Riadok sa po 30 minútach prestane považovať za blokujúci vďaka TTL self-healingu.

### 10.6 Idempotencia Zvid renderu

Každý render má `idempotencyKey`:

- bežný beh: `brand-wp-<wp_post_id>-v1`,
- testovací beh: `brand-test-<wp_post_id>-<theme_id>`.

Ak by rovnaký beh omylom odoslal render dvakrát, Zvid by pri rovnakej idempotencyKey nemal vytvoriť druhý platený render.

### 10.7 Slack alerting

Slack má dve úlohy:

- **Slack Draft Preview** - pri `auto_publish = FALSE` pošle náhľad témy, titulku, kariet, boardu, obrázka a článku. Pri testovacom behu má správa hlavičku `TEST DRY RUN`.
- **Slack Error Alert** - pri chybe pošle uzol, workflow, článok, detail chyby a príznak `Fatal`. Pri Zvid limite pridá značku `[ZVID KREDITY / RATE LIMIT]`.

Slack kanál sa číta z `config.slack_channel_id`, takže kanál môžete zmeniť bez úpravy workflowu.

### 10.8 Orientačné prevádzkové náklady

Presné ceny závisia od vášho plánu OpenRouteru, Zvid.io, Bufferu a n8n. Nasledujúca tabuľka je orientačná spotreba na **100 pinov**:

| Služba | Spotreba na 100 pinov | Poznámka |
|---|---|---|
| Zvid.io | 100 platených renderov = 100 kreditov | validácia 0 kreditov, polling 0 kreditov |
| Zvid.io pri retry | +0 až +10 kreditov | iba ak render zlyhá a článok sa spracuje znova |
| OpenRouter LLM | 100 až 200 volaní | 1 volanie na článok, 1 retry iba pri neplatnom JSONe |
| Buffer | 0 ďalších kreditov nad rámec plánu | závisí od plánu a počtu kanálov |
| Pinterest | 0 | publikovanie cez Buffer |
| n8n | závisí od plánu | 48 behov denne pri 30-minútovom intervale |
| Google Sheets | 0 | v rámci bezplatného limitu |
| NocoDB | 0 pri self-hosted | závisí od hostingu |
| Slack | 0 | v rámci plánu |

Hrubý odhad nákladov na 100 pinov:

- **Zvid.io:** 100 kreditov (presná cena podľa cenníka Zvid.io),
- **OpenRouter:** približne 100 až 200 krátkých chat completion volaní s modelom `deepseek/deepseek-v4.1-flash`,
- **ostatné služby:** zanedbateľné alebo v rámci existujúcich plánov.

Pri 3 pinoch denne je 100 pinov približne 33 dní prevádzky. Pri 1 pine denne je to 100 dní. Ak chcete držať náklady pod kontrolou, nastavte `daily_cap = 3` a `max_per_run = 1`.

### 10.9 Bezpečnostné zásady a riešenie problémov

- Všetky credentials spravujte iba v n8n, nikdy ich nevkladajte do repozitára ani do Google Sheets.
- Pri exporte workflowu z n8n pred commitom skontrolujte, že neobsahuje reálne ID ani tajomstvá.
- Pri zmene `auto_publish` na `TRUE` vždy skontrolujte `daily_cap`, `max_per_run` a `min_publish_date`.
- Ak chcete dočasne zastaviť publikovanie, nastavte `auto_publish = FALSE`.
- Pri ladení promptu držte `auto_publish = FALSE` a testujte na vzorových článkoch.
- Sledujte `workflow_errors`; ak sa opakuje rovnaká chyba, vyriešte príčinu namiesto zvyšovania retry.

Prehľad najčastejších chýb a ich riešení je v tejto dokumentácii vyššie.

---
