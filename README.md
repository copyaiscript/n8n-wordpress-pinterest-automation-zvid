# WordPress → Zvid.io → Pinterest: automatizácia obsahu cez n8n

> Kompletný open-source blueprint v slovenčine pre automatické publikovanie článkov z WordPressu na Pinterest s dynamickou 4:5 grafikou z Zvid.io, stavovou databázou v NocoDB a riadením cez Google Sheets.
>
> Autor a prípadová štúdia: [evolum.sk](https://evolum.sk)

![verzia](https://img.shields.io/badge/verzia-v1.0.0-blue)
![licencia](https://img.shields.io/badge/licencia-MIT-green)
![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![Zvid.io](https://img.shields.io/badge/Zvid.io-4%3A5%20render-pink)
![NocoDB](https://img.shields.io/badge/NocoDB-state%20%26%20dedup-purple)
![jazyk](https://img.shields.io/badge/dokument%C3%A1cia-sloven%C4%8Dina-blue)

---

## Obsah

1. [Úvod a prehľad riešenia](#1-úvod-a-prehľad-riešenia)
2. [Architektúra systému](#2-architektúra-systému)
3. [Prečo táto architektúra funguje bezúdržbovo](#3-prečo-táto-architektúra-funguje-bezúdržbovo)
4. [Ochrana proti duplicitám a úpravám článkov: Edit-Immunity](#4-ochrana-proti-duplicitám-a-úpravám-článkov-edit-immunity)
5. [Životný cyklus príspevku v NocoDB](#5-životný-cyklus-príspevku-v-nocodb)
6. [Anatómia 4:5 Zvid.io šablóny a rotácia 8 tém](#6-anatómia-45-zvidio-šablóny-a-rotácia-8-tém)
7. [Referenčná príručka Google Sheets](#7-referenčná-príručka-google-sheets)
8. [Databázová schéma NocoDB a rozšírenie na ďalšie siete](#8-databázová-schéma-nocodb-a-rozšírenie-na-ďalšie-siete)
9. [Návod na nasadenie krok za krokom](#9-návod-na-nasadenie-krok-za-krokom)
10. [Error handling, ochrana SQLite a prevádzkové náklady](#10-error-handling-ochrana-sqlite-a-prevádzkové-náklady)

Dodatočné dokumenty:

- [`docs/01-nasadenie-krok-za-krokom.md`](docs/01-nasadenie-krok-za-krokom.md) - podrobný inštalačný checklist
- [`docs/02-prompt-engineering-a-seo.md`](docs/02-prompt-engineering-a-seo.md) - prompt, limity a Pinterest SEO
- [`docs/03-riesenie-problemov.md`](docs/03-riesenie-problemov.md) - časté chyby a ich riešenie

---

## 1. Úvod a prehľad riešenia

Tento repozitár je kompletný, znovu použiteľný blueprint pre automatizáciu, ktorá z každého nového článku na WordPressovom webe vytvorí originálny Pinterest pin. Systém si sám stiahne nové príspevky cez verejné WordPress REST API, nechá jazykový model pripraviť texty pre grafiku aj SEO popis pinu, vygeneruje 4:5 obrázok v Zvid.io, uloží stav do NocoDB a pin publikuje cez Buffer GraphQL API. O úspechoch aj chybách informuje v Slakove.

Riešenie je určené pre:

- **živnostníkov a malé firmy**, ktoré publikujú blog na WordPresse a chcú pravidelný príspevok na Pinterest bez ručnej práce,
- **marketingové agentúry**, ktoré spravujú obsahové weby viacerých klientov a potrebujú opakovateľný proces s minimom údržby,
- **obsahové weby a redakcie**, ktoré potrebujú konzistentnú vizuálnu identitu pinu bez závislosti od fotobánk,
- **vývojárov a n8n špecialistov**, ktorí hľadajú overený vzor pre kombináciu WordPress, LLM, Zvid.io, NocoDB a Bufferu.

### Čo automatizácia rieši

Ručné publikovanie na Pinterest býva prvý krok, ktorý pri obsahovom webe vypadne. Článok vyjde, ale pin nevznikne, pretože niekto musí vymyslieť nadpis, vybrať obrázok, napísať popis, pridať odkaz a vybrať board. Pri desiatkach článkov mesačne sa z toho stane neudržateľná rutina. Tento workflow ju celú presúva na stroj a človeku necháva iba kontrolu konfigurácie a prípadný zásah pri chybe.

### Kľúčové vlastnosti

- **Plná parametrizácia cez Google Sheets.** Doména WordPressu, názov značky, boardy, témy, limity aj system prompt sú v tabuľke. Pri zmene webu alebo klienta nemusíte otvárať n8n.
- **Žiadne webhooky z WordPressu.** Systém pravidelne číta verejné REST API a rozhoduje podľa pôvodného dátumu publikovania. Úprava starého článku tak nikdy nespustí nový pin.
- **Edit-Immunity a dvojkľúčová deduplikácia.** Kontroluje sa `wp_post_id` aj striktne normalizovaná `canonical_url`. Pred zápisom existuje druhá kontrola proti súbehu.
- **Self-healing po 30 minútach.** Zaseknutý stav `rendering` sa po 30 minútach považuje za expirovaný a ďalší beh môže článok spracovať znova.
- **Originálna HTML grafika namiesto fotobanky.** Zvid.io vykreslí 1080 × 1350 px kartu s dvoma textovými blokmi, ikonami a rotujúcou farebnou témou.
- **Rotácia 8 tém bez opakovania.** Algoritmus vyberie vždy ďalšiu tému tak, aby po sebe nenasledovala rovnaká farba.
- **Univerzálna dátová schéma.** Tabuľka `social_posts` obsahuje stĺpec `platform`, takže pripraviť Instagram, LinkedIn alebo Facebook je otázka nového publikačného uzla, nie novej databázy.
- **Bezpečný štart.** Predvolené `auto_publish = FALSE` vytvára iba návrhy a posiela náhľady do Slacku. Zapnutie publikovania je vedomý krok.
- **Zrozumiteľné slovenské chyby.** Chýbajúci parameter v `config` zastaví beh s jasnou hláškou `Chýba povinný parameter v liste config`.
- **Ochrana pred zbytočnými kreditmi.** `idempotencyKey`, denný limit, dávkový limit a deduplikácia pred volaním LLM aj Zvid.io.

### Čo v repozitári nájdete

```text
README.md, LICENSE, .gitignore
workflows/wp-to-pinterest-zvid-nocodb.json
schemas/google-sheets/{config.csv, boards.csv, themes.csv, pinterest-automation-config-sablona.xlsx}
schemas/nocodb/tables-schema.json
templates/zvid/{template-4x5-brand-card.html, icons-library.json, sample-render-payload.json}
docs/{01-nasadenie-krok-za-krokom.md, 02-prompt-engineering-a-seo.md, 03-riesenie-problemov.md}
```

### Rýchly prehľad toku

1. `Schedule Trigger` spustí workflow každých 30 minút, prípadne ho spustíte ručne.
2. Workflow načíta `config`, `boards` a `themes` z Google Sheets.
3. Overí povinné parametre a načíta existujúce záznamy z NocoDB.
4. Skontroluje denný limit a `min_publish_date`.
5. Stiahne 20 najnovších článkov z WordPress REST API cez `wp_base_url`.
6. Vyfiltruje články podľa `post.date`, nie podľa `post.modified`.
7. Deduplikuje podľa `wp_post_id` a `canonical_url`.
8. Pre každý nový článok vyberie tému, zavolá OpenRouter a zvaliduje JSON.
9. Vytvorí riadok `social_posts` v stave `rendering` a spustí Zvid.io render.
10. Po dokončení renderu uloží `render_url` a stav `ready`.
11. Pri `auto_publish = TRUE` publikuje pin cez Buffer a uloží `published`.
12. Pri chybe zapíše riadok do `workflow_errors`, nastaví `failed` a pošle Slack alert.

---

## 2. Architektúra systému

Architektúra je navrhnutá ako jeden n8n workflow s jasne oddelenými vrstvami. Každá externá služba má jednu zodpovednosť a dá sa samostatne vymeniť alebo vypnúť.

```mermaid
flowchart LR
    subgraph CONTROL["Control Plane"]
        GS["Google Sheets<br/>config / boards / themes"]
    end

    subgraph ORCH["Orchestrácia"]
        N8N["n8n workflow<br/>Schedule Trigger každých 30 min"]
    end

    subgraph STATE["State a deduplikácia"]
        DB["NocoDB<br/>social_posts + workflow_errors"]
    end

    subgraph SOURCE["Zdroj obsahu"]
        WP["WordPress REST API<br/>wp_base_url"]
    end

    subgraph AI["Textová inteligencia"]
        LLM["OpenRouter LLM<br/>JSON objekt pre pin"]
    end

    subgraph RENDER["Grafický render"]
        ZVID["Zvid.io<br/>Headless HTML render"]
        CDN["CDN obrázka<br/>PNG 1080 x 1350"]
    end

    subgraph PUBLISH["Distribúcia"]
        BUF["Buffer GraphQL API<br/>createPost"]
        PIN["Pinterest board"]
    end

    subgraph ALERTS["Monitoring"]
        SLACK["Slack<br/>náhľady a chybové alerty"]
    end

    GS -->|"konfigurácia a témy"| N8N
    WP -->|"20 najnovších článkov"| N8N
    N8N <-->|"čítanie stavu a zápis výsledku"| DB
    N8N -->|"system_prompt + text článku"| LLM
    LLM -->|"JSON s 9 poľami"| N8N
    N8N -->|"šablóna + premenné"| ZVID
    ZVID -->|"hotový render"| CDN
    CDN -->|"render_url"| N8N
    N8N -->|"pin_title, popis, obrázok, board"| BUF
    BUF -->|"pin"| PIN
    N8N -->|"draft alebo chyba"| SLACK
```

### Legenda vrstiev

| Vrstva | Nástroj | Zodpovednosť | Kde sa nastavuje |
|---|---|---|---|
| Zdroj obsahu | WordPress REST API | verejný titulok, obsah, dátum, URL, kategórie | `config.wp_base_url` |
| Control Plane | Google Sheets | prompt, limity, boardy, farby, hlavné vypínače | `schemas/google-sheets/` |
| Stav a deduplikácia | NocoDB | `social_posts`, `workflow_errors` | `schemas/nocodb/tables-schema.json` |
| Orchestrácia | n8n | polling, validácia, retry, vetvenie, error handling | `workflows/wp-to-pinterest-zvid-nocodb.json` |
| Textová inteligencia | OpenRouter LLM | tvorba nadpisu, kariet a SEO popisu | `config.system_prompt` |
| Grafický render | Zvid.io | HTML/CSS šablóna na PNG 1080 × 1350 | `templates/zvid/` |
| Distribúcia | Buffer GraphQL API | publikovanie na Pinterest board | `config.buffer_channel_id`, `boards` |
| Alerting | Slack | náhľady pri `auto_publish = FALSE` a chybové hlášky | `config.slack_channel_id` |

### Dôležité vlastnosti architektúry

- **Všetky externé služby sú volané z jedného workflow.** Nemusíte udržiavať samostatné scenáre pre čítanie WordPressu, LLM, render a publikovanie.
- **Google Sheets je iba konfigurácia.** Neobsahuje históriu publikovania ani stav spracovania.
- **NocoDB je jediný zdroj pravdy o tom, čo sa už spracovalo.** Ak chcete zmeniť pravidlo deduplikácie, meníte ho na jednom mieste.
- **Žiadne tajomstvá v repozitári.** Workflow obsahuje iba názvy credentials (`OpenRouter API`, `Zvid API`, `Google Sheets`, `NocoDB`, `Buffer GraphQL`, `Slack Alerts`) a placeholder hodnoty pre externé ID.
- **WordPress je iba zdroj.** Nepotrebuje plugin, webhook ani prístupové údaje. Stačí verejné REST API.

### Konfiguračné placeholder hodnoty

Pri importe workflowu a vytváraní tabuľky nahraďte tieto hodnoty:

| Placeholder | Kde sa nachádza | Čím ho nahradiť |
|---|---|---|
| `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` | Google Sheets uzly | ID vašej Google Tabuľky |
| `REPLACE_WITH_NOCODB_BASE_ID` | NocoDB uzly | ID vašej NocoDB base |
| `REPLACE_WITH_SOCIAL_POSTS_TABLE_ID` | NocoDB uzly pre `social_posts` | ID tabuľky `social_posts` |
| `REPLACE_WITH_ERRORS_TABLE_ID` | NocoDB uzly pre `workflow_errors` | ID tabuľky `workflow_errors` |
| `REPLACE_WITH_ZVID_TEMPLATE_ID` | `config` v Google Sheets | ID šablóny v Zvid.io |
| `REPLACE_WITH_BUFFER_CHANNEL_ID` | `config` v Google Sheets | ID Pinterest kanála v Bufferi |
| `REPLACE_WITH_DEFAULT_BOARD_ID` | `config` v Google Sheets | ID východiskového Pinterest boardu v Bufferi |
| `REPLACE_WITH_SLACK_CHANNEL_ID` | `config` v Google Sheets | ID Slack kanála pre notifikácie |
| `REPLACE_WITH_BOARD_ID_1..3` | list `boards` | ID boardov pre jednotlivé kategórie |

---

## 3. Prečo táto architektúra funguje bezúdržbovo

### Oddelenie konfigurácie od stavu

Google Sheets a NocoDB majú v systéme úplne odlišnú úlohu:

- **Google Sheets je Control Plane.** Obsahuje veci, ktoré majiteľ webu mení vedome: zapnutie publikovania, denný limit, hraničný dátum, system prompt, mapovanie kategórií na boardy a farby tém. Tabuľka je malá, prehľadná a dá sa upravovať bez znalosti n8n.
- **NocoDB je Data Plane.** Obsahuje záznamy o každom spracovanom článku: stav, použitú tému, vygenerované texty, render URL, ID pinu a chybový log. Je to relačná databáza s unique kľúčom a filtrami.

Prečo to nie je jedna tabuľka? Pretože konfigurácia sa číta pri každom behu a nesmie sa pomiešať s prevádzkovými dátami. Keď sa v NocoDB objaví nový riadok, nesmie to ovplyvniť napríklad rotáciu tém alebo denný limit. A naopak, keď niekto zmení prompt v Google Sheets, nesmie prepísať históriu už publikovaných pinov.

Praktický dôsledok: **zmena promptu, farby alebo boardu nevyžaduje zásah do n8n**. Ak chcete zmeniť tón copywritingu, upravíte bunku v Google Sheets a ďalší beh už použije nový text. Ak chcete zmeniť vizuál, pridáte tému do listu `themes`. Ak chcete utlmiť publikovanie, prepnete `auto_publish` na `FALSE`.

### Prečo nepoužívame WordPress webhooky

WordPress vie pri publikovaní článku alebo pri jeho úprave poslať webhook. Na prvý pohľad sa to zdá ako ideálne riešenie: článok vyjde a hneď sa spustí pin. V praxi má tento prístup tri problémy:

1. **Úprava starého článku je nová udalosť.** Keď redaktor opraví preklep v článku spred roka, WordPress pošle ďalší webhook s rovnakým ID. Bez zložitej logiky by systém vytvoril nový pin na starý článok.
2. **Publikovanie a koncepty.** Webhooky sa správajú rôzne podľa pluginu, cache a spôsobu publikovania. Pri hromadných importoch alebo schváleniach článkov v administrácii vzniká šum.
3. **Kreditná a API záťaž.** Každý webhook je nový beh. Ak web publikuje 30 článkov naraz alebo dochádza k opravám, automatizácia môže zbytočne volať LLM a Zvid.io.

Preto systém pracuje **pollingom**: každých 30 minút si stiahne 20 najnovších článkov a použije vlastné pravidlá. Kľúčové pravidlo je, že filter pracuje s poľom `post.date` (pôvodný dátum publikovania), nikdy nie s poľom `post.modified` (dátum poslednej úpravy). Úprava starého článku teda nijako neovplyvní filter a článok sa buď preskočí podľa dátumu, alebo sa zachytí deduplikáciou podľa ID a URL.

Polling má aj ďalšiu výhodu: ak n8n na chvíľu nebeží, po spustení si jednoducho dobehne všetko, čo mu chýba, bez straty udalostí. Pri rozumnom `daily_cap` a `max_per_run` nevznikne žiadna lavína.

### Prečo dynamická HTML grafika namiesto fotobanky

Fotobanka je rýchla na začiatok, ale pri dlhodobom pravidelnom publikovaní má niekoľko nevýhod:

- obrázky sa opakujú a pin vyzerá ako generický obsah,
- licenčné podmienky a atribúcia komplikujú použitie v komerčnej brandovej komunikácii,
- text na obrázku treba dopĺňať ručne alebo ďalším nástrojom,
- vizuálna identita sa ťažko udrží konzistentná naprieč desiatkami pinov.

Zvid.io je headless renderovacia služba, ktorá vezme HTML/CSS šablónu a vyplní premenné. My ju používame na 4:5 kartu 1080 × 1350 px, ktorá obsahuje:

- veľký nadpis s možnosťou zvýrazniť jedno alebo dve slová kontrastným boxom,
- dve karty s ikonou, nadpisom a krátkym podtextom,
- farebnú tému z 8 pripravených variácií,
- päť typov pozadia: `solid`, `grid`, `dots`, `diagonal`, `glow`.

Výhody tohto prístupu:

- **Konzistentný vizuál.** Každý pin vyzerá ako súčasť jednej značky.
- **Presné texty.** Texty priamo z LLM sú vložené do šablóny a validované ešte pred renderom.
- **Žiadne externé obrázky.** Šablóna je čisté HTML/CSS a inline SVG, takže render nezávisí od dostupnosti fotobanky.
- **Nízka cena a rýchlosť.** Jeden render stojí jeden Zvid kredit a beží asynchrónne.
- **Jednoduchá zmena.** Nová téma je nový riadok v Google Sheets, nová šablóna je nový HTML súbor a ID v `config`.

### Prečo LLM s prísnym validátorom

Jazykový model je vhodný na copywriting, ale nie je zárukou platného JSONu. Preto workflow obsahuje:

- požiadavku na čistý JSON bez markdown blokov,
- `response_format: { type: "json_object" }`,
- `repairJSON()` na odstránenie markdown fences, typografických úvodzoviek a trailing čiarok,
- sanitizáciu `headline` a skrátenie textov na hranici slova,
- kontrolu dĺžok všetkých 5 textových polí a 2 SEO polí,
- kontrolu čechizmov, dlhých pomlčiek a zakázaných AI otvorení,
- jeden automatický retry s popisom chýb,
- pri druhom zlyhaní zápis do `workflow_errors` a Slack alert bez plateného renderu.

Model a teplota sa čítajú z Google Sheets (`openrouter_model`, `openrouter_temperature`). Predvolená hodnota v šablóne je `deepseek/deepseek-v4.1-flash` s teplotou `0.4`, čo dáva dostatočnú tvorivosť a zároveň stabilný JSON.

### Prečo Buffer a nie priame Pinterest API

Buffer GraphQL API publikuje na Pinterest board cez `boardServiceId`, rieši autentifikáciu a poskytuje `post.id` pre spätné dohľadanie pinu. Pri prechode na priame Pinterest API vymeníte iba dva uzly (`Build Buffer Payload` a `Buffer Create Pin`) a časť error klasifikácie. Zvyšok workflowu a dátovej schémy zostáva rovnaký.

---

## 4. Ochrana proti duplicitám a úpravám článkov: Edit-Immunity

Najdôležitejšia prevádzková vlastnosť celého systému je, že **starý článok sa nikdy nepretvorí na nový pin len preto, že ho niekto upravil**, a že **ten istý článok sa nikdy nespracuje dvakrát** ani pri súbehu dvoch behov.

### Rozhodovací diagram

```mermaid
flowchart TD
    A["Schedule Trigger alebo Manual Trigger"] --> B["Načítaj config, boards, themes z Google Sheets"]
    B --> C{"Sú všetky povinné parametre v config?"}
    C -- "nie" --> CERR["Chýba povinný parameter v liste config: kľúč"]
    C -- "áno" --> D["Načítaj social_posts z NocoDB"]
    D --> E["Daily Cap & Date Guard"]
    E --> F{"Je prekročený daily_cap alebo je test bez test režimu?"}
    F -- "áno" --> STOP["Koniec behu bez volania WP"]
    F -- "nie" --> G["WP REST GET /wp-json/wp/v2/posts?per_page=20"]
    G --> H["Normalize & Filter New Posts"]
    H --> I{"post.date >= min_publish_date?"}
    I -- "nie, starý alebo upravený článok" --> SKIP["Preskoč článok"]
    I -- "áno" --> J["canonical_url normalizácia + routing boardu"]
    J --> K{"Existuje wp_post_id ALEBO canonical_url v NocoDB?"}
    K -- "áno, status ready alebo published" --> SKIP
    K -- "áno, rendering mladší ako 30 min" --> SKIP
    K -- "nie, alebo rendering starší ako 30 min" --> L["Limit na max_per_run a Loop Over Items"]
    L --> M["LLM OpenRouter + validácia JSON + 1 retry"]
    M --> N["Anti-Race Guard: znova načítaj social_posts"]
    N --> O{"Je článok už v stave ready, published alebo mladšom rendering?"}
    O -- "áno" --> SKIP
    O -- "nie" --> P["NocoDB Insert Rendering: status = rendering"]
    P --> Q["Zvid.io render + polling"]
    Q --> R{"Render hotový?"}
    R -- "áno" --> S["status = ready, ulož render_url a zvid_job_id"]
    R -- "nie, po 6 pokusoch" --> T["Build Failure: workflow_errors + status = failed + Slack alert"]
    S --> U{"auto_publish = TRUE?"}
    U -- "nie" --> V["Slack Draft Preview a návrat do Loop"]
    U -- "áno" --> W["Buffer createPost"]
    W --> X{"Buffer OK?"}
    X -- "áno" --> Y["status = published, external_post_id, published_at"]
    X -- "nie" --> T
```

### Pravidlo 1: filter podľa `post.date`, nikdy `post.modified`

WordPress REST API vracia pri každom článku dve dátumové polia:

- `date` - dátum pôvodného publikovania,
- `modified` - dátum poslednej úpravy.

Workflow v uzle `Normalize & Filter New Posts` používa výhradne `p.date`. Ak by používal `modified`, každá oprava preklepu v starom článku by posunula dátum na aktuálny a článok by prešiel cez `min_publish_date`. Preto je v kóde výslovne skomentované, že filter používa `post.date`.

Datumová hranica sa nastavuje v `config.min_publish_date`. Pri štarte odporúčame nastaviť dátum nasadenia alebo neskorší, aby systém nespracoval celý starší archív. Neskôr môžete hranicu vedome posunúť dozadu a spustiť riadený backfill.

### Pravidlo 2: dvojkľúčová deduplikácia

Deduplikácia prebieha v uzle `Deduplicate Against NocoDB` ešte pred volaním OpenRouteru a Zvid.io. Kontrolujú sa dva kľúče:

1. **`wp_post_id`** - presné číselné ID článku z WordPressu.
2. **striktne normalizovaná `canonical_url`** - obe strany sa normalizujú rovnakou funkciou, takže sa správne porovnajú aj staršie riadky zapísané s `https://` alebo s koncovým lomítkom.

Normalizácia `canonical_url` je úplne univerzálna pre akúkoľvek doménu:

- odstráni protokol (`http://`, `https://`),
- odstráni `www.`,
- prevedie doménu a cestu na lowercase,
- odstráni query parametre a anchor,
- odstráni koncové lomítko.

Príklad:

```text
Vstup:  https://www.vas-web.sk/Clanok-o-N8N/?utm_source=newsletter#sekcia
Výstup: vas-web.sk/clanok-o-n8n
```

Blokujúce stavy sú:

- `ready`,
- `published`,
- `rendering`, ale iba ak je riadok mladší ako 30 minút.

Stavy `failed` a `test_dry_run` sa považujú za nespracované, takže po oprave chyby môže článok prejsť znova.

### Pravidlo 3: Anti-Race Guard pred zápisom

Medzi prvou deduplikáciou a zápisom do NocoDB ubehne nejaký čas: volanie LLM, validácia, prípadný retry. Ak by rovnaký workflow bežal dvakrát súbežne, mohli by oba behy prejsť prvou kontrolou a oba by vytvorili riadok. Preto je tesne pred `NocoDB Insert Rendering` zaradený uzol `NocoDB Reload Before Insert` a `Anti-Race Guard`:

1. znova načíta `social_posts` z NocoDB,
2. skontroluje rovnaké dvojkľúčové pravidlo,
3. ak už existuje blokujúci riadok, vráti prázdny výsledok a zápis sa nevykoná.

Tým je chránený aj súbeh manuálneho a plánovaného spustenia.

### Pravidlo 4: 30-minútový TTL self-healing

Ak Zvid.io render zlyhá tak, že sa riadok zasekne v stave `rendering`, systém by sa mohol zablokovať navždy. Preto obe deduplikačné kontroly používajú TTL 30 minút:

- `rendering` riadok mladší ako 30 minút blokuje ďalšie spracovanie,
- `rendering` riadok starší ako 30 minút sa považuje za expirovaný a neblokuje.

Tým sa zabezpečí, že po výpadku Zvid.io alebo po prerušení behu sa článok v ďalšom cykle spracuje znova. Rovnaký princíp je popísaný aj v stavovom diagrame nižšie.

### Pravidlo 5: limit na dávku a denný strop

Aj keď je deduplikácia spoľahlivá, workflow má ďalšie poistky:

- `max_per_run` (alias `batch_limit`) obmedzí počet článkov spracovaných v jednom behu. Predvolená hodnota je `1`.
- `daily_cap` obmedzí počet pinov za posledných 24 hodín. Počítajú sa iba riadky s `platform = pinterest` v stavoch `ready` a `published`. Predvolená hodnota je `3`.
- `Loop Over Items` spracúva články po jednom s `batchSize = 1`, aby nevznikali súbežné zápisy do SQLite databázy NocoDB.

### Pravidlo 6: testovací režim

Dedikovaný trigger `Test Latest WP Post` nastaví `test_latest_post = true`. V tomto režime:

- obchádza sa denný limit a dátumová hranica,
- deduplikácia sa zámerne obchádza, aby sa dal opakovať test na poslednom článku,
- riadok sa zapíše so stavom `test_dry_run`,
- `auto_publish` sa vždy vyhodnotí ako `FALSE`.

Testovací režim teda vytvorí návrh a Slack náhľad, ale nikdy nepublikuje pin.

---

## 5. Životný cyklus príspevku v NocoDB

Tabuľka `social_posts` je stavový automat. Jeden riadok reprezentuje jeden článok pre jeden kanál.

```mermaid
stateDiagram-v2
    [*] --> novy
    state "nový článok (nie je v DB)" as novy
    state "rendering" as rendering
    state "ready" as ready
    state "published" as published
    state "failed" as failed
    state "test_dry_run" as test_dry_run
    state "expirovaný rendering (TTL 30 min)" as expired

    novy --> rendering: NocoDB Insert Rendering
    novy --> test_dry_run: Test Latest WP Post
    rendering --> ready: Zvid render OK
    rendering --> failed: chyba Zvidu alebo timeout
    ready --> published: Buffer createPost OK
    ready --> failed: chyba Bufferu
    rendering --> expired: po 30 minútach bez výsledku
    expired --> novy: ďalší beh môže článok spracovať znova
    test_dry_run --> [*]: iba návrh, bez publikovania
    failed --> [*]: čaká na manuálnu opravu
    published --> [*]: hotový pin
```

### Význam jednotlivých stavov

| Stav | Kedy vzniká | Čo znamená | Blokuje ďalšie spracovanie? |
|---|---|---|---|
| `rendering` | Po úspešnej AI validácii a pred Zvid renderom | Článok sa práve spracúva | Áno, iba ak je mladší ako 30 minút |
| `ready` | Zvid render vrátil `completed` a URL na CDN | Obrázok existuje, čaká na publikovanie | Áno |
| `published` | Buffer úspešne vytvoril pin | Pin je publikovaný | Áno |
| `failed` | Chyba Zvidu, Bufferu alebo validácie | Riadok treba preskúmať | Nie |
| `test_dry_run` | Beh cez trigger `Test Latest WP Post` | Skúšobný návrh bez publikovania | Nie |
| `draft` | Voliteľný manuálny stav | Pripravený návrh | Nie |

### Expirácia po 30 minútach

Expirácia nie je samostatný zápis do databázy. Je to pravidlo v čítacích uzloch `Deduplicate Against NocoDB` a `Anti-Race Guard`. Ak `status = rendering` a od `created_at` ubehlo viac ako 30 minút, riadok sa pri deduplikácii ignoruje. Ak by ste chceli, môžete si takéto riadky v NocoDB manuálne prepnúť na `failed`, ale workflow to nevyžaduje.

### Ako sa počíta denný limit

Denný limit sa počíta z riadkov `social_posts`:

```text
publishedLast24h =
  počet riadkov, kde
    platform = pinterest
    AND status IN (ready, published)
    AND published_at alebo created_at je v posledných 24 hodinách
```

Ak je `publishedLast24h >= daily_cap`, workflow skončí ešte pred volaním WordPress REST API. Tým šetrí nielen Zvid a LLM kredity, ale aj požiadavky na WordPress.

### Ako sa vyberá téma

Rotácia tém je v uzle `Select Theme Round-Robin`:

1. Načíta sa posledný riadok `social_posts` podľa `Id` zostupne (`NocoDB Load Last Theme`, limit 1).
2. Zistí sa `theme_id` posledného riadku.
3. Nájde sa jeho index v poli aktívnych tém z listu `themes`.
4. Vyberie sa nasledujúci index modulo počet aktívnych tém.
5. Ak by z nejakého dôvodu vyšla rovnaká téma ako posledná, cyklus sa posunie o ďalšiu, kým sa nenájde iná téma.

Ak v NocoDB ešte nie je žiadny riadok, vyberie sa prvá aktívna téma. Ak máte v `themes` iba jednu aktívnu tému, opakovanie je povolené.

### Ako sa vyberá board

Board sa vyberá v uzle `Normalize & Filter New Posts` podľa poradia pravidiel v `boards`:

1. Ak článok patrí do `content_type = studia` podľa CPT slugu, URL cesty alebo WP kategórie, priradí sa board zo stĺpca `board_service_id` pre tento riadok.
2. Rovnako sa vyhodnotí `content_type = terminologia`.
3. Všetko ostatné sa mapuje podľa `wp_category_id` na riadok s `content_type = clanok`.
4. Ak kategória nie je v `boards`, použije sa riadok s `is_default = TRUE`, prípadne riadok zodpovedajúci `config.buffer_board_default`.

Tento mechanizmus dovoľuje mapovať rôzne kategórie, custom post type aj URL prefixy na rôzne Pinterest boardy bez zmeny workflowu.

---

## 6. Anatómia 4:5 Zvid.io šablóny a rotácia 8 tém

### Plátno a rozloženie

Šablóna `templates/zvid/template-4x5-brand-card.html` má presný rozmer 1080 × 1350 px, čo je pomer 4:5 vhodný pre Pinterest.

```mermaid
flowchart TB
    subgraph CANVAS["Plátno 1080 x 1350 px"]
        direction TB
        BG["Pozadie podľa bg_type<br/>solid / grid / dots / diagonal / glow"]
        HL["Headline<br/>x=110, y=110, šírka 860<br/>Oswald 700, 84 px, line-height 100 px"]
        C1["Karta 1<br/>x=74, y=661, 920 x 192 px<br/>rotate -4°, radius 52 px"]
        C2["Karta 2<br/>x=74, y=836, 920 x 192 px<br/>rotate +4°, radius 52 px"]
        ICON["Ikonová dlaždica<br/>152 x 152 px, radius 32 px<br/>inline SVG 90 x 90 px"]
        TXT["Text karty<br/>Montserrat 700 36 px title<br/>Inter 600 26 px subtitle"]
        BG --> HL
        BG --> C1
        BG --> C2
        C1 --> ICON
        C1 --> TXT
        C2 --> ICON
        C2 --> TXT
    end
```

### Bezpečné okraje a mriežka

- Vľavo a vpravo odporúčame minimálne 74 px okraj pre karty a 110 px pre nadpis.
- Nadpis začína na `top: 110px` a má šírku 860 px, vnútorný textový blok má šírku 700 px a `padding-left: 20px`.
- Karty sú vysoké 192 px, široké 920 px, s `border-radius: 52px`.
- Prvá karta je naklonená o -4°, druhá o +4°.
- Ikonová dlaždica má 152 px a obsahuje SVG 90 × 90 px.

### 5 textových polí

| Premenná | Zdroj | Limit znakov | Vizuál |
|---|---|---|---|
| `headline` | LLM `headline` | 24 až 44 vrátane hviezdičiek | Hlavný nadpis, uppercase, Oswald 700 84 px |
| `card1_title` | LLM `card1_title` | 12 až 24 | Nadpis prvej karty, Montserrat 700 36 px |
| `card1_subtitle` | LLM `card1_subtitle` | 30 až 56 | Podtext prvej karty, Inter 600 26 px |
| `card2_title` | LLM `card2_title` | 12 až 24 | Nadpis druhej karty |
| `card2_subtitle` | LLM `card2_subtitle` | 30 až 56 | Podtext druhej karty |

### Parsovanie `*zvýraznených slov*`

Model dostane v prompte inštrukciu označiť hviezdičkami jedno alebo dve najdôležitejšie vecné slová v nadpise. Príklad:

```text
AKO CHRÁNIŤ *FIREMNÉ DÁTA* V *N8N* PODĽA GDPR?
```

Workflow v uzle `Build Zvid Request` prevedie tento text na HTML span so zvýrazňujúcim boxom:

- `display: inline-block`,
- `background: highlight_bg`,
- `color: highlight_text`,
- `padding: 10px 20px`,
- `line-height: 84px`,
- `margin-left: 3px`,
- `transform: rotate(1.5deg)`,
- `transform-origin: left top`.

V HTML šablóne v režime náhľadu rovnaké pravidlo rieši malý JavaScript, ktorý rozdelí text na riadky a aplikuje triedu `.hl`. V Zvid.io produkcii sa používa hotové HTML, pretože Zvid TEXT element nevykonáva vlastný `<style>` blok.

### 8 inline SVG ikon

Ikony sú v súbore `templates/zvid/icons-library.json`. Všetky používajú `viewBox="0 0 24 24"`, `stroke="currentColor"`, `stroke-width="2.2"` a pevné `fill` atribúty bez CSS premenných.

| Ikona | Použitie |
|---|---|
| `x-grid` | problém, obmedzenie, nesprávny prístup |
| `lock` | vlastníctvo, bezpečnosť, ochrana údajov |
| `bolt` | rýchlosť, automatizácia, okamžitý výsledok |
| `chart` | rast, dáta, merateľný prínos |
| `check` | riešenie, správny postup, splnený cieľ |
| `gear` | technológia, nastavenie, proces |
| `search` | SEO, vyhľadávanie, objaviteľnosť |
| `layers` | štruktúra, vrstvy, komplexný systém |

Ak LLM vráti neznámu ikonu, validátor ju nahradí fallbackom:

- `card1_icon` = `x-grid`,
- `card2_icon` = `bolt`.

### 8 farebných tém

List `themes` obsahuje 8 overených tém. Každá téma definuje 11 farieb a typ pozadia:

| Stĺpec | Význam |
|---|---|
| `theme_id` | jedinečný identifikátor témy |
| `active` | `TRUE` alebo `FALSE`, neaktívne témy sa ignorujú |
| `bg_type` | `solid`, `grid`, `dots`, `diagonal` alebo `glow` |
| `bg_primary` | hlavná farba pozadia |
| `bg_secondary` | sekundárna farba pre mriežku, bodky alebo prechod |
| `text_color` | farba hlavného nadpisu |
| `highlight_bg` | pozadie zvýrazneného slova |
| `highlight_text` | farba textu zvýrazneného slova |
| `card_bg` | pozadie kariet |
| `card_border` | farba vnútorného rámu karty |
| `card_title_color` | farba nadpisu karty |
| `card_sub_color` | farba podtextu karty |
| `icon_bg` | pozadie ikonovej dlaždice |
| `icon_color` | farba ikony |

Prehľad 8 tém:

| Téma | Typ pozadia | Hlavná farba | Akcent | Charakter |
|---|---|---|---|---|
| `magenta_flat` | `solid` | `#E61D5F` | `#111111` | výrazná energetická značka |
| `obsidian_dark` | `solid` | `#111115` | `#E61D5F` | tmavý prémiový vzhľad |
| `editorial_light` | `solid` | `#F5F4F0` | `#E61D5F` | svetlý magazínový štýl |
| `deep_slate` | `solid` | `#0F172A` | `#E61D5F` | technický tmavý styl |
| `soft_blush` | `solid` | `#FCE7EF` | `#111111` | jemný svetlý kontrast |
| `magenta_grid` | `grid` | `#E61D5F` | `#111111` | mriežka na živej farbe |
| `carbon_dots` | `dots` | `#16161A` | `#E61D5F` | technické bodkované pozadie |
| `warm_sand` | `solid` | `#EFECE6` | `#E61D5F` | teplý neutrálny štýl |

Typy pozadia:

- `solid` - jednofarebné pozadie,
- `grid` - mriežka 48 × 48 px s priehľadnosťou 30 %,
- `dots` - bodkovaná matica 28 × 28 px s priehľadnosťou 55 %,
- `diagonal` - diagonálny prechod v pomere 58 % / 58,2 %,
- `glow` - jemný radiálny svit v pravom hornom rohu.

Do listu `themes` môžete pridať vlastnú tému. Stačí skopírovať riadok, zmeniť `theme_id`, farby a nastaviť `active = TRUE`. Workflow ju automaticky zahrnie do rotácie.

### Algoritmus rotácie bez opakovania

Rotácia je jednoduchá, ale odolná:

```text
1. lastThemeId = theme_id posledného riadku social_posts (podľa Id desc)
2. ak neexistuje, zober theme_id posledného riadku v histórii
3. lastIdx = index(lastThemeId) v aktívnych témach
4. nextIdx = (lastIdx + 1) mod počet aktívnych tém
5. selected = témy[nextIdx]
6. ak selected.theme_id == lastThemeId a počet tém > 1:
       posun nextIdx o 1 a opakuj najviac počet tém
7. vráť selected
```

Praktický výsledok: ak máte 8 aktívnych tém, po sebe idúce piny majú vždy inú farbu a cyklus sa po 8 pinoch zopakuje. Ak tému dočasne vypnete (`active = FALSE`), cyklus sa automaticky skráti na 7 aktívnych bez zásahu do kódu.

---

## 7. Referenčná príručka Google Sheets

Konfiguračný balík je v `schemas/google-sheets/`. Súbor `pinterest-automation-config-sablona.xlsx` obsahuje tri hárky s názvami `config`, `boards` a `themes`. Po nahratí na Google Drive ho otvorte v Google Sheets a skopírujte obsah do svojej tabuľky.

Dôležité pravidlo: názvy hárkov musia byť presne `config`, `boards` a `themes`. Workflow ich číta podľa názvu.

### 7.1 List `config`

List `config` má dva stĺpce: `key` a `value`. Každý riadok je jeden parameter.

| Kľúč | Typ | Príklad | Význam | Vplyv na správanie |
|---|---|---|---|---|
| `wp_base_url` | URL | `https://vas-web.sk` | Základná adresa WordPressu | Workflow z nej skladá `wp_base_url/wp-json/wp/v2/posts?per_page=20...`; koncové lomítko sa odstráni |
| `brand_name` | text | `Vaša Značka` | Názov značky | Používa sa v prompte a v pomocných textoch |
| `auto_publish` | boolean | `FALSE` | Hlavný vypínač publikovania | `FALSE` = iba render a Slack náhľad; `TRUE` = Buffer pin |
| `backfill_enabled` | boolean | `FALSE` | Informačný prepínač pre starší archív | V predvolenom stave `FALSE`; backfill sa robí vedomým posunom `min_publish_date` |
| `min_publish_date` | dátum | `2026-12-15` | Minimálny dátum publikovania článku | Porovnáva sa s `post.date`, nikdy s `post.modified` |
| `daily_cap` | číslo | `3` | Max pinov za posledných 24 hodín | Počítajú sa iba `ready` a `published` pre Pinterest |
| `max_per_run` | číslo | `1` | Max článkov na jeden beh | Použije sa v `Deduplicate` a v `Parse Settings` |
| `batch_limit` | číslo | `1` | Alias k `max_per_run` | Držte v zhode s `max_per_run` |
| `openrouter_model` | text | `deepseek/deepseek-v4.1-flash` | Model pre OpenRouter | Načíta sa do `Build AI Request` |
| `openrouter_temperature` | číslo | `0.4` | Teplota modelu | Nižšia hodnota = stabilnejší JSON |
| `zvid_template_id` | text | `REPLACE_WITH_ZVID_TEMPLATE_ID` | ID šablóny v Zvid.io | Povinné, bez fallbacku |
| `buffer_channel_id` | text | `REPLACE_WITH_BUFFER_CHANNEL_ID` | ID kanála v Bufferi | Povinné, bez fallbacku |
| `buffer_board_default` | text | `REPLACE_WITH_DEFAULT_BOARD_ID` | ID východiskového boardu | Povinné, používa sa pri nezaradených článkoch |
| `slack_channel_id` | text | `REPLACE_WITH_SLACK_CHANNEL_ID` | ID Slack kanála | Povinné, používa sa v oboch Slack uzloch |
| `slack_notify_success` | boolean | `TRUE` | Prepínač úspešných notifikácií | Rezervované pre rozšírenie |
| `system_prompt` | viacriadkový text | plné znenie promptu | Hlavný prompt pre LLM | Vkladá sa do `messages[0].content` |

Povinné parametre: `wp_base_url`, `brand_name`, `auto_publish`, `min_publish_date`, `daily_cap`, `max_per_run`, `openrouter_model`, `openrouter_temperature`, `zvid_template_id`, `buffer_channel_id`, `buffer_board_default`, `slack_channel_id`, `system_prompt`.

Ak niektorý z nich chýba alebo je prázdny, uzol `Parse Settings` vyhodí chybu:

```text
Chýba povinný parameter v liste config: názov_kľúča
```

Workflow sa v takom prípade zastaví ešte pred volaním WordPressu, LLM, Zvidu aj Bufferu.

### 7.2 List `boards`

List `boards` mapuje WordPress kategórie, custom post type a URL cesty na Pinterest boardy.

| Stĺpec | Typ | Význam |
|---|---|---|
| `wp_category_id` | číslo | ID kategórie vo WordPresse |
| `wp_category_slug` | text | slug kategórie vo WordPresse |
| `board_name` | text | ľudský názov boardu pre prehľad |
| `board_service_id` | text | ID boardu v Bufferi, ktoré sa posiela v GraphQL mutácii |
| `is_default` | boolean | `TRUE` pre východiskový board, ak kategória nesedí |
| `content_type` | enum | `clanok`, `terminologia` alebo `studia` |
| `cpt_slugs` | zoznam oddelený čiarkou | slugy custom post type, napr. `slovnik` |
| `url_paths` | zoznam oddelený čiarkou | URL prefixy, napr. `/slovnik/` |

Poradie vyhodnotenia v uzle `Normalize & Filter New Posts`:

1. `content_type = studia` vyhráva, ak článok sedí na `cpt_slugs`, `url_paths` alebo `wp_category_id` daného riadku.
2. `content_type = terminologia` sa vyhodnotí rovnako.
3. Ostatné články sa mapujú cez `wp_category_id` na riadok s `content_type = clanok`.
4. Ak sa nenájde zhoda, použije sa `is_default = TRUE` alebo board podľa `buffer_board_default`.

Ukážkové mapovanie v `boards.csv`:

| `wp_category_id` | `wp_category_slug` | `board_name` | `board_service_id` | `is_default` | `content_type` | `cpt_slugs` | `url_paths` |
|---|---|---|---|---|---|---|---|
| `476` | `web` | `Clanky z blogu` | `REPLACE_WITH_BOARD_ID_1` | `TRUE` | `clanok` | - | - |
| `475` | `seo` | `Clanky z blogu` | `REPLACE_WITH_BOARD_ID_1` | `FALSE` | `clanok` | - | - |
| `474` | `socialne-siete` | `Clanky z blogu` | `REPLACE_WITH_BOARD_ID_1` | `FALSE` | `clanok` | - | - |
| `522` | `slovnik` | `Slovnik a terminologia` | `REPLACE_WITH_BOARD_ID_2` | `FALSE` | `terminologia` | `slovnik` | `/slovnik/` |
| `525` | `studie-a-projekty` | `Studie a projekty` | `REPLACE_WITH_BOARD_ID_3` | `FALSE` | `studia` | `studie-projekty,studie-a-projekty` | `/studie-a-projekty/,/studie-projekty/` |
| `115` | `ostatne` | `Clanky z blogu` | `REPLACE_WITH_BOARD_ID_1` | `FALSE` | `clanok` | - | - |

Čísla kategórií sú iba ukážka. Nahraďte ich skutočnými ID kategórií z vášho WordPressu a boardy skutočnými ID z Bufferu. Ak váš web používa iné kategórie, jednoducho prepíšte riadky a prípadne pridajte ďalšie.

### 7.3 List `themes`

List `themes` definuje farebné témy pre grafiku. Stĺpce sú popísané v kapitole 6. Po riadkoch:

| `theme_id` | `active` | `bg_type` | `bg_primary` | `bg_secondary` | `text_color` | `highlight_bg` | `highlight_text` | `card_bg` | `card_border` | `card_title_color` | `card_sub_color` | `icon_bg` | `icon_color` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `magenta_flat` | `TRUE` | `solid` | `#E61D5F` | `#E61D5F` | `#FFFFFF` | `#111111` | `#FFFFFF` | `#111111` | `#111111` | `#FFFFFF` | `#E5E5E5` | `#E61D5F` | `#111111` |
| `obsidian_dark` | `TRUE` | `solid` | `#111115` | `#24242D` | `#FFFFFF` | `#E61D5F` | `#FFFFFF` | `#1E1E26` | `#3A3A46` | `#FFFFFF` | `#CCCCCC` | `#E61D5F` | `#FFFFFF` |
| `editorial_light` | `TRUE` | `solid` | `#F5F4F0` | `#E4E1D8` | `#111111` | `#E61D5F` | `#FFFFFF` | `#111111` | `#111111` | `#FFFFFF` | `#E5E5E5` | `#E61D5F` | `#FFFFFF` |
| `deep_slate` | `TRUE` | `solid` | `#0F172A` | `#1E293B` | `#FFFFFF` | `#E61D5F` | `#FFFFFF` | `#1E293B` | `#334155` | `#FFFFFF` | `#CBD5E1` | `#E61D5F` | `#FFFFFF` |
| `soft_blush` | `TRUE` | `solid` | `#FCE7EF` | `#F8D3DF` | `#111111` | `#111111` | `#FFFFFF` | `#111111` | `#111111` | `#FFFFFF` | `#E5E5E5` | `#E61D5F` | `#FFFFFF` |
| `magenta_grid` | `TRUE` | `grid` | `#E61D5F` | `#F2467E` | `#FFFFFF` | `#111111` | `#FFFFFF` | `#111111` | `#111111` | `#FFFFFF` | `#E5E5E5` | `#E61D5F` | `#111111` |
| `carbon_dots` | `TRUE` | `dots` | `#16161A` | `#2E2E36` | `#FFFFFF` | `#E61D5F` | `#FFFFFF` | `#222228` | `#3A3A44` | `#FFFFFF` | `#D4D4D8` | `#E61D5F` | `#FFFFFF` |
| `warm_sand` | `TRUE` | `solid` | `#EFECE6` | `#E4DFD6` | `#111111` | `#E61D5F` | `#FFFFFF` | `#141414` | `#141414` | `#FFFFFF` | `#E5E5E5` | `#E61D5F` | `#FFFFFF` |

Témy `diagonal` a `glow` nie sú v predvolenej sade obsiahnuté, ale šablóna ich podporuje. Ak chcete vyskúšať `diagonal`, nastavte v novom riadku `bg_type = diagonal` a farby `bg_primary` a `bg_secondary`. Pre `glow` použite tmavšie `bg_primary` a výraznejší `bg_secondary`.

### 7.4 Ako skontrolovať, že Google Sheets je správne prepojený

1. Otvorte workflow v n8n a nájdite uzly `Get Config`, `Get Boards` a `Get Themes`.
2. V každom uzle skontrolujte credential `Google Sheets` a document ID `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` nahradený vaším ID.
3. Manuálne spustite workflow s `auto_publish = FALSE`.
4. V exekučnom logu skontrolujte výstup uzla `Parse Settings`: musí obsahovať objekt `config`, pole `boards` a pole `themes`.

---

## 8. Databázová schéma NocoDB a rozšírenie na ďalšie siete

Schéma je v `schemas/nocodb/tables-schema.json`. Vytvorte jednu base (predvolený názov `SOCIAL_HUB`) a v nej dve tabuľky.

### 8.1 Tabuľka `social_posts`

| Stĺpec | Typ | Povinný | Význam |
|---|---|---|---|
| `id` | AutoNumber | áno | PK, používa sa na round-robin výber témy |
| `wp_post_id` | Number | áno | presné číselné ID článku z WordPressu, Kľúč 1 |
| `canonical_url` | SingleLineText, Unique | áno | normalizovaná URL bez protokolu, www, query, anchora a koncového lomítka, Kľúč 2 |
| `wp_title` | SingleLineText | áno | pôvodný titulok článku |
| `wp_category` | SingleLineText | nie | slug alebo názov kategórie, prípadne `nezaradene` |
| `wp_published_at` | DateTime | áno | pôvodný dátum publikovania `post.date` |
| `platform` | SingleSelect | áno | `pinterest`, `instagram`, `facebook`, `linkedin`; predvolene `pinterest` |
| `status` | SingleSelect | áno | `draft`, `rendering`, `ready`, `published`, `failed`, `test_dry_run` |
| `theme_id` | SingleLineText | áno | použitá téma z listu `themes` |
| `headline` | SingleLineText | áno | hlavný nadpis s `*highlight*` značkami |
| `card1_title` | SingleLineText | áno | nadpis prvej karty |
| `card1_subtitle` | SingleLineText | áno | podtext prvej karty |
| `card2_title` | SingleLineText | áno | nadpis druhej karty |
| `card2_subtitle` | SingleLineText | áno | podtext druhej karty |
| `card1_icon` | SingleLineText | nie | názov ikony z 8-člennej množiny |
| `card2_icon` | SingleLineText | nie | názov ikony z 8-člennej množiny |
| `pin_title` | SingleLineText | áno | 42 až 65 znakov, hlavná fráza v prvých 40 znakoch |
| `pin_description` | LongText | áno | 200 až 260 znakov podľa promptu, validátor 170 až 285 |
| `board_service_id` | SingleLineText | áno | Buffer `boardServiceId` z listu `boards` |
| `zvid_job_id` | SingleLineText | nie | ID render jobu v Zvid.io |
| `render_url` | URL | nie | verejná URL obrázka na CDN Zvid.io |
| `external_post_id` | SingleLineText | nie | ID pinu v Bufferi alebo v cieľovej sieti |
| `created_at` | CreatedTime | áno | automatický čas vytvorenia riadku |
| `published_at` | DateTime | nie | čas publikovania pinu |

Dôležité obmedzenie: `canonical_url` by malo mať v NocoDB nastavený unique index. Workflow kontroluje duplicitu aj logicky, ale unique index je posledná ochrana na úrovni databázy.

### 8.2 Tabuľka `workflow_errors`

| Stĺpec | Typ | Povinný | Význam |
|---|---|---|---|
| `id` | AutoNumber | áno | PK |
| `workflow_name` | SingleLineText | áno | názov workflowu alebo jeho fallback |
| `node_name` | SingleLineText | áno | uzol, v ktorom chyba vznikla |
| `canonical_url` | SingleLineText | áno | článok, pri ktorom chyba nastala |
| `error_message` | LongText | áno | detail chyby, orezaný na 2000 znakov |
| `is_fatal` | Checkbox | áno | `true` pri HTTP 401, 403, 429 alebo pri Zvid limite 402, 429 |
| `created_at` | CreatedTime | áno | automatický čas zápisu |

### 8.3 Chybová vetva

Všetky chybové výstupy HTTP uzlov a `Error Trigger` smerujú do spoločnej vetvy:

```text
Build Failure
  -> NocoDB Log Error (workflow_errors)
  -> Has Social Row?
       -> áno: NocoDB Mark Failed (social_posts.status = failed)
       -> Slack Error Alert
       -> nie: Slack Error Alert
```

Chybové výstupy sú na uzloch:

- `WP REST Posts`
- `AI Pin Content`
- `AI Retry`
- `Zvid Submit Image`
- `Zvid Poll Job`
- `Buffer Create Pin`
- `Error Trigger`

### 8.4 Rozšírenie na Instagram, LinkedIn alebo X

Tabuľka `social_posts` je navrhnutá ako multi-channel. Stĺpec `platform` je SingleSelect s možnosťami `pinterest`, `instagram`, `facebook`, `linkedin`. Ak chcete pridať ďalšiu sieť:

1. **Pridajte hodnotu do `platform`** v NocoDB (napríklad `instagram` alebo `linkedin`). Pri X použite existujúci štýl a doplňte hodnotu `x` do schémy.
2. **Pridajte nový publikačný uzol** do workflowu, ktorý číta rovnaké polia (`pin_title`, `pin_description`, `render_url`, `headline`, karty).
3. **Oddelte deduplikáciu podľa platformy.** V uzloch `Deduplicate Against NocoDB` a `Anti-Race Guard` je podmienka `platform = pinterest`. Pre novú sieť skopírujte vetvu alebo parametrizujte platformu.
4. **Nastavte limity pre sieť.** Denný limit `daily_cap` je dnes spoločný pre Pinterest. Pri viacerých sieťach odporúčame pridať do `config` samostatné kľúče, napríklad `daily_cap_instagram`, alebo počítať limit podľa `platform`.
5. **Prispôsobte obsah.** Formát popisu pre LinkedIn je dlhší a bez hashtagov na konci, pre X je potrebný krátky text a obrázok 16:9. Môžete pridať samostatný prompt alebo transformačný uzol, ktorý z rovnakých vstupov vytvorí text pre danú sieť.

Výhoda: **nemeníte databázovú schému**. Jeden článok môže mať viac riadkov s rovnakým `canonical_url`, ale rôznym `platform`. Unique index na `canonical_url` by ste v takom prípade nahradili zloženým unique kľúčom `canonical_url + platform`.

---

## 9. Návod na nasadenie krok za krokom

Cieľom je funkčná inštalácia do približne 15 až 30 minút. Podrobný checklist je aj v `docs/01-nasadenie-krok-za-krokom.md`.

### Krok 1: Príprava účtov a kľúčov

Potrebujete:

- n8n inštanciu (cloud alebo self-hosted),
- Google účet pre Google Sheets,
- NocoDB base s API tokenom,
- OpenRouter API kľúč,
- Zvid.io účet a API kľúč,
- Buffer účet s pripojeným Pinterest kanálom,
- Slack workspace a kanál pre notifikácie.

### Krok 2: Nahrajte Google Sheets šablónu

1. Stiahnite `schemas/google-sheets/pinterest-automation-config-sablona.xlsx`.
2. Nahrajte ho na Google Drive.
3. Kliknite pravým tlačidlom a zvoľte `Otvoriť v Google Sheets`.
4. Skontrolujte, že máte tri listy: `config`, `boards`, `themes`.
5. V liste `config` vyplňte:
   - `wp_base_url` = adresa vášho WordPressu, napr. `https://vas-web.sk`,
   - `brand_name` = názov vašej značky,
   - `zvid_template_id` = ID šablóny zo Zvid.io (doplníte v kroku 4),
   - `buffer_channel_id` = ID Pinterest kanála z Bufferu,
   - `buffer_board_default` = ID východiskového Pinterest boardu,
   - `slack_channel_id` = ID Slack kanála,
   - `system_prompt` nechajte zo šablóny alebo upravte podľa seba,
   - `auto_publish` nechajte `FALSE`.
6. V liste `boards` nahraďte `REPLACE_WITH_BOARD_ID_1..3` skutočnými ID boardov z Bufferu a upravte `wp_category_id` podľa vášho WordPressu.
7. List `themes` môžete nechať nezmenený.

### Krok 3: Vytvorte NocoDB base a tabuľky

1. V NocoDB vytvorte novú base, napríklad `SOCIAL_HUB`.
2. Vytvorte tabuľku `social_posts` presne podľa `schemas/nocodb/tables-schema.json`.
3. Vytvorte tabuľku `workflow_errors` presne podľa rovnakej schémy.
4. V tabuľke `social_posts` nastavte unique index na `canonical_url`.
5. Vytvorte API token s prístupom na túto base.
6. Poznamenajte si:
   - `base_id`,
   - `table_id` tabuľky `social_posts`,
   - `table_id` tabuľky `workflow_errors`.

### Krok 4: Vytvorte Zvid.io šablónu

1. Otvorte `templates/zvid/template-4x5-brand-card.html` a `templates/zvid/icons-library.json`.
2. Vytvorte v Zvid.io image šablónu 1080 × 1350 px s 5 textovými premennými, 2 ikonovými premennými a sadou tém.
3. V Zvid.io šablóne použite inline štýly, pretože TEXT element nepodporuje `<style>` blok. Vzorový payload je v `templates/zvid/sample-render-payload.json`.
4. Pred prvým plateným renderom zavolajte validačný endpoint `POST /api/render/validate/api-key` (0 kreditov).
5. Skontrolujte, že validácia vráti `valid: true`.
6. Skopírujte ID šablóny a vložte ho do `config.zvid_template_id`.

Ak chcete najprv otestovať iba HTML šablónu bez Zvid.io, otvorte `template-4x5-brand-card.html` v prehliadači a nahraďte premenné ručne alebo cez jednoduchý skript. Šablóna má v sebe parser `*zvýraznených slov*` aj knižnicu 8 ikon.

### Krok 5: Pripojte Buffer a Pinterest boardy

1. V Bufferi overte, že máte pripojený Pinterest kanál.
2. Cez Buffer GraphQL API (alebo podporu v Bufferi) zistite:
   - `channelId` Pinterest kanála,
   - `boardServiceId` pre každý Pinterest board.
3. Doplňte `buffer_channel_id` a `buffer_board_default` do `config`.
4. Doplňte `board_service_id` do listu `boards` pre jednotlivé kategórie.
5. Skontrolujte, že aspoň jeden riadok v `boards` má `is_default = TRUE`.

### Krok 6: Importujte workflow do n8n

1. Otvorte n8n a zvoľte import workflowu zo súboru.
2. Vyberte `workflows/wp-to-pinterest-zvid-nocodb.json`.
3. Workflow sa naimportuje ako neaktívny (`active = false`).
4. Vytvorte alebo priraďte credentials s presnými názvami:
   - `OpenRouter API` typu OpenRouter API,
   - `Zvid API` typu HTTP Header Auth,
   - `Google Sheets` typu Google Sheets OAuth2,
   - `NocoDB` typu NocoDB API Token,
   - `Buffer GraphQL` typu HTTP Header Auth,
   - `Slack Alerts` typu Slack OAuth2.
5. V Google Sheets uzloch nahraďte `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` vaším ID tabuľky.
6. V NocoDB uzloch nahraďte:
   - `REPLACE_WITH_NOCODB_BASE_ID` vaším `base_id`,
   - `REPLACE_WITH_SOCIAL_POSTS_TABLE_ID` ID tabuľky `social_posts`,
   - `REPLACE_WITH_ERRORS_TABLE_ID` ID tabuľky `workflow_errors`.
7. Skontrolujte, že v uzle `WP REST Posts` je URL dynamická:

```text
={{ $json.wp_base_url.replace(/\/$/, '') }}/wp-json/wp/v2/posts?per_page=20&orderby=date&order=desc&status=publish&_fields=id,date,link,title,content,categories,type
```

8. Skontrolujte, že oba Slack uzly čítajú kanál z `Parse Settings`, nie z pevnej hodnoty.
9. Uložte workflow.

### Krok 7: Bezpečný testovací beh

Pred testom skontrolujte:

- `auto_publish = FALSE`,
- `daily_cap = 3`,
- `max_per_run = 1`,
- `batch_limit = 1`,
- `min_publish_date` nastavené na dátum, ktorý zachytí aspoň jeden článok, napríklad dátum posledného článku,
- Zvid kredity aspoň 1.

Postup:

1. Spustite workflow manuálne cez `Test Latest WP Post`.
2. Sledujte exekúciu v n8n.
3. Skontrolujte výstup `Parse Settings`: musia byť načítané všetky povinné parametre.
4. Skontrolujte výstup `Normalize & Filter New Posts`: článok musí mať správny `board_service_id` a `content_type`.
5. Skontrolujte výstup `Parse & Validate AI JSON`: `ok` musí byť `true`.
6. Skontrolujte NocoDB: vznikol riadok `social_posts` so stavom `test_dry_run` alebo `ready` s `render_url`.
7. Otvorte `render_url` a overte, že obrázok má 1080 × 1350 px a korektnú diakritiku.
8. Skontrolujte Slack: mal prísť náhľad s témou, titulkom, kartami, boardom, obrázkom a odkazom na článok.
9. Skontrolujte, že Buffer nebol volaný a žiadny pin nevznikol.

Ak všetko sedí, môžete prejsť na skúšobné publikovanie na testovací board:

1. V `boards` nastavte testovací board pre jednu kategóriu.
2. Dočasne nastavte `auto_publish = TRUE`, `daily_cap = 1`, `max_per_run = 1`.
3. Spustite workflow manuálne cez `Manual Trigger` na jednom článku.
4. Skontrolujte NocoDB `status = published` a `external_post_id`.
5. Skontrolujte Pinterest board a URL pinu.
6. Vráťte `auto_publish = FALSE`, kým nebudete spokojní s kvalitou.

### Krok 8: Aktivácia a prvý ostrý beh

1. Nastavte `auto_publish = TRUE`.
2. Nastavte `min_publish_date` na aktuálny dátum alebo dátum nasadenia.
3. Nechajte `daily_cap = 3`, `max_per_run = 1`, `batch_limit = 1`.
4. Aktivujte workflow v n8n.
5. Počkať na prvý plánovaný beh alebo spustiť manuálne.
6. Sledujte prvé 3 piny a stav `workflow_errors`.

### Krok 9: Postupné dopublikovanie staršieho archívu

Backfill robte vždy konzervatívne a vedome:

1. Overte, že Zvid kredity a Buffer limity sedia.
2. V `config` nastavte `min_publish_date` dozadu, napríklad na dátum, od ktorého chcete archivované články spracovať.
3. Ponechajte `daily_cap = 3`, `max_per_run = 1`, `batch_limit = 1`.
4. `backfill_enabled` môžete prepnúť na `TRUE` ako poznámku pre tím, ale hlavným riadiacim prvkom je `min_publish_date`.
5. Nechajte workflow bežať niekoľko dní alebo týždňov. Pri 3 pinoch denne sa 100 článkov spracuje približne za 33 dní.
6. Po dokončení vráťte `min_publish_date` na aktuálny dátum a `backfill_enabled` na `FALSE`.

Nikdy nedvíhajte `max_per_run` a `daily_cap` naraz bez kontroly kvality pinov a limitov Zvidu. Radšej spracujte menej článkov denne a udržte stabilnú kvalitu.

### Krok 10: Kontrola po nasadení

Po prvom týždni skontrolujte:

- počet `published` riadkov v NocoDB,
- počet `failed` riadkov a `workflow_errors`,
- priemernú dĺžku renderu,
- počet retry LLM,
- stav Zvid kreditov,
- či sa témy striedajú bez opakovania,
- či boardy zodpovedajú kategóriám článkov,
- či `canonical_url` v NocoDB neobsahuje duplicity.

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

Prehľad najčastejších chýb a ich riešení je v `docs/03-riesenie-problemov.md`.

---

## Licencia

Tento projekt je licencovaný pod licenciou MIT. Viac v súbore [`LICENSE`](LICENSE).

## Autor a prípadová štúdia

Vzniklo ako technický podklad k prípadovej štúdii na [evolum.sk](https://evolum.sk). Ak vám blueprint pomohol, dajte repozitáru hviezdičku a prispôsobte si ho svojej značke.
