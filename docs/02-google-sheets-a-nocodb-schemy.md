# 02 - Google Sheets a NocoDB schémy

> Kompletná referenčná príručka konfiguračných listov `config`, `boards`, `themes` a databázových tabuliek `social_posts` a `workflow_errors`.

Strojové súbory: [`schemas/google-sheets/`](../schemas/google-sheets/) a [`schemas/nocodb/tables-schema.json`](../schemas/nocodb/tables-schema.json).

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
