# 01 - Architektúra a deduplikácia

> Detailný technický rozbor architektúry, Control Plane a Data Plane, Edit-Immunity ochrany proti duplicitám a stavového automatu NocoDB. Hlavný prehľad nájdete v [`README.md`](../README.md).

## 1. Prehľad riešenia a kľúčové vlastnosti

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
