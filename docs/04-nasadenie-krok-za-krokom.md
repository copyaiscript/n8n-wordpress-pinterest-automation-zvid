# 04 - Nasadenie krok za krokom

Tento dokument je podrobný checklist prvej inštalácie a overenia automatizácie WordPress -> Zvid.io -> Pinterest cez n8n.

## 0. Predpoklady

Pred začiatkom si pripravte:

- [ ] n8n inštanciu s právom vytvárať workflow a credentials
- [ ] Google účet a prístup ku Google Sheets
- [ ] NocoDB inštanciu s právom vytvoriť base a tabuľky
- [ ] OpenRouter API kľúč
- [ ] Zvid.io účet a API kľúč
- [ ] Buffer účet s pripojeným Pinterest kanálom
- [ ] Slack workspace a kanál pre notifikácie
- [ ] WordPress web s verejným REST API

Overenie WordPress REST API:

```text
GET https://vas-web.sk/wp-json/wp/v2/posts?per_page=1
```

Odpoveď musí byť HTTP 200 a JSON pole s článkami. Ak web používa bezpečnostný plugin, ktorý blokuje REST API, povoľte verejný prístup aspoň na čítanie `/wp/v2/posts`.

## 1. Google Sheets

### 1.1 Nahratie šablóny

- [ ] Stiahnite `schemas/google-sheets/pinterest-automation-config-sablona.xlsx`
- [ ] Nahrajte súbor na Google Drive
- [ ] Otvorte ho cez `Otvoriť v Google Sheets`
- [ ] Skontrolujte tri listy: `config`, `boards`, `themes`

### 1.2 Naplnenie listu config

V liste `config` vyplňte hodnoty:

| Kľúč | Čo vložiť |
|---|---|
| `wp_base_url` | `https://vas-web.sk` |
| `brand_name` | názov vašej značky |
| `auto_publish` | `FALSE` |
| `backfill_enabled` | `FALSE` |
| `min_publish_date` | dnešný dátum alebo dátum posledného článku |
| `daily_cap` | `3` |
| `max_per_run` | `1` |
| `batch_limit` | `1` |
| `openrouter_model` | `deepseek/deepseek-v4.1-flash` |
| `openrouter_temperature` | `0.4` |
| `zvid_template_id` | `REPLACE_WITH_ZVID_TEMPLATE_ID` |
| `buffer_channel_id` | `REPLACE_WITH_BUFFER_CHANNEL_ID` |
| `buffer_board_default` | `REPLACE_WITH_DEFAULT_BOARD_ID` |
| `slack_channel_id` | `REPLACE_WITH_SLACK_CHANNEL_ID` |
| `slack_notify_success` | `TRUE` |
| `system_prompt` | plné znenie promptu zo šablóny |

Poznámka: hodnoty `REPLACE_WITH_...` sú zámerné placeholdery. Workflow ich považuje za prázdne, kým ich nenahradíte skutočnými ID. Pri prvom behu vám uzol `Parse Settings` presne povie, ktorý parameter chýba.

### 1.3 Naplnenie listu boards

| Stĺpec | Význam |
|---|---|
| `wp_category_id` | číselné ID kategórie z WordPressu |
| `wp_category_slug` | slug kategórie |
| `board_name` | názov boardu pre ľudí |
| `board_service_id` | ID boardu z Bufferu |
| `is_default` | `TRUE` pre východiskový board |
| `content_type` | `clanok`, `terminologia` alebo `studia` |
| `cpt_slugs` | slugy custom post type oddelené čiarkou |
| `url_paths` | URL prefixy oddelené čiarkou |

Skontrolujte:

- [ ] aspoň jeden riadok má `is_default = TRUE`
- [ ] všetky `board_service_id` sú nahradené reálnymi ID
- [ ] `wp_category_id` zodpovedajú kategóriám vo WordPressu

### 1.4 List themes

- [ ] nechajte predvolených 8 tém alebo upravte farby
- [ ] aspoň jedna téma má `active = TRUE`
- [ ] `bg_type` je jedno z: `solid`, `grid`, `dots`, `diagonal`, `glow`

## 2. NocoDB

### 2.1 Vytvorenie base a tabuliek

- [ ] Vytvorte base s názvom napríklad `SOCIAL_HUB`
- [ ] Vytvorte tabuľku `social_posts` podľa `schemas/nocodb/tables-schema.json`
- [ ] Vytvorte tabuľku `workflow_errors` podľa rovnakej schémy
- [ ] V tabuľke `social_posts` nastavte `canonical_url` ako unique
- [ ] Vytvorte API token s prístupom na túto base

### 2.2 Overenie stĺpcov social_posts

Skontrolujte presné názvy:

```text
id, wp_post_id, canonical_url, wp_title, wp_category, wp_published_at,
platform, status, theme_id, headline, card1_title, card1_subtitle,
card2_title, card2_subtitle, card1_icon, card2_icon, pin_title,
pin_description, board_service_id, zvid_job_id, render_url,
external_post_id, created_at, published_at
```

### 2.3 Overenie stĺpcov workflow_errors

```text
id, workflow_name, node_name, canonical_url, error_message, is_fatal, created_at
```

### 2.4 Poznamenajte si ID

- [ ] `base_id`
- [ ] `table_id` pre `social_posts`
- [ ] `table_id` pre `workflow_errors`

## 3. Zvid.io šablóna

- [ ] Otvorte `templates/zvid/template-4x5-brand-card.html`
- [ ] Vytvorte image šablónu 1080 x 1350 px s 5 textovými poľami a 2 ikonovými poľami
- [ ] Použite inline štýly, pretože Zvid TEXT element nepodporuje `<style>` blok
- [ ] Skontrolujte, že šablóna obsahuje všetky variabilné farby z listu `themes`
- [ ] Otestujte validačný endpoint `POST /api/render/validate/api-key` (0 kreditov)
- [ ] Skontrolujte odpoveď `valid: true`
- [ ] Skopírujte ID šablóny do `config.zvid_template_id`

Vzorový payload pre test:

- [ ] otvorte `templates/zvid/sample-render-payload.json`
- [ ] nahraďte `REPLACE_WITH_ZVID_TEMPLATE_ID` vaším ID šablóny
- [ ] odošlite na validačný endpoint
- [ ] skontrolujte, že sa všetky premenné nahradili

## 4. Buffer a Pinterest

- [ ] V Bufferi overte pripojený Pinterest kanál
- [ ] Zistite `channelId` kanála
- [ ] Zistite `boardServiceId` pre každý board
- [ ] Doplňte `buffer_channel_id` do `config`
- [ ] Doplňte `buffer_board_default` do `config`
- [ ] Doplňte `board_service_id` do listu `boards`

## 5. Slack

- [ ] Vytvorte alebo vyberte Slack kanál pre notifikácie
- [ ] Zistite ID kanála
- [ ] Doplňte `slack_channel_id` do `config`
- [ ] Overte, že Slack aplikácia má právo posielať správy do kanála

## 6. n8n import a credentials

### 6.1 Import workflowu

- [ ] V n8n zvoľte import workflowu zo súboru
- [ ] Vyberte `workflows/wp-to-pinterest-zvid-nocodb.json`
- [ ] Skontrolujte, že workflow je neaktívny (`active = false`)

### 6.2 Vytvorenie credentials

Názvy credentials musia presne zodpovedať názvom v uzloch:

| Názov v n8n | Typ | Použitie |
|---|---|---|
| `OpenRouter API` | OpenRouter API | `AI Pin Content`, `AI Retry` |
| `Zvid API` | HTTP Header Auth | `Zvid Submit Image`, `Zvid Poll Job` |
| `Google Sheets` | Google Sheets OAuth2 | `Get Config`, `Get Boards`, `Get Themes` |
| `NocoDB` | NocoDB API Token | všetky NocoDB uzly |
| `Buffer GraphQL` | HTTP Header Auth | `Buffer Create Pin` |
| `Slack Alerts` | Slack OAuth2 | `Slack Draft Preview`, `Slack Error Alert` |

### 6.3 Nahradenie placeholderov v uzloch

- [ ] V Google Sheets uzloch nahraďte `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID`
- [ ] V NocoDB uzloch nahraďte `REPLACE_WITH_NOCODB_BASE_ID`
- [ ] V NocoDB uzloch pre `social_posts` nahraďte `REPLACE_WITH_SOCIAL_POSTS_TABLE_ID`
- [ ] V NocoDB uzloch pre `workflow_errors` nahraďte `REPLACE_WITH_ERRORS_TABLE_ID`

### 6.4 Kontrola dynamických parametrov

- [ ] `WP REST Posts` používa `$json.wp_base_url`
- [ ] oba Slack uzly používajú `$('Parse Settings').first().json.config.slack_channel_id`
- [ ] v uzloch nie je pevne zapísané žiadne ID kanála, boardu, šablóny ani tabuľky
- [ ] `Parse Settings` obsahuje kontrolu povinných parametrov

## 7. Suchý beh bez publikovania

### 7.1 Pred testom

- [ ] `auto_publish = FALSE`
- [ ] `daily_cap = 3`
- [ ] `max_per_run = 1`
- [ ] `batch_limit = 1`
- [ ] `min_publish_date` zachytí aspoň jeden článok
- [ ] Zvid kredity aspoň 1

### 7.2 Spustenie

- [ ] spustite workflow cez `Test Latest WP Post`
- [ ] skontrolujte zelenú exekúciu
- [ ] `Parse Settings` obsahuje `config`, `boards`, `themes`
- [ ] `Normalize & Filter New Posts` vracia aspoň jeden článok
- [ ] `Parse & Validate AI JSON` vracia `ok: true`
- [ ] `Build Social Row` obsahuje `wp_post_id`, `canonical_url`, `pin_title`, `pin_description`
- [ ] v NocoDB vznikol riadok so stavom `test_dry_run` alebo `ready`
- [ ] `render_url` je dostupná a obrázok má 1080 x 1350 px
- [ ] Slack prišiel náhľad s obrázkom a odkazom
- [ ] Buffer nebol volaný

### 7.3 Kontrola diakritiky na obrázku

Skontrolujte, že obrázok obsahuje korektné znaky:

```text
ĽŠČŤŽÝÁÍÉÚÄÔŇĎŔ ľščťžýáíéúäôňďŕ
```

Ak sú znaky rozbité, zvoľte iný font s podporou `latin-ext` alebo použiť fallback `Arial`.

## 8. Skúšobné publikovanie

- [ ] v `boards` dočasne nastavte testovací board
- [ ] dočasne nastavte `auto_publish = TRUE`
- [ ] `daily_cap = 1`, `max_per_run = 1`
- [ ] spustite workflow manuálne
- [ ] skontrolujte NocoDB `status = published` a `external_post_id`
- [ ] skontrolujte pin na Pinterest boarde
- [ ] skontrolujte, že URL pinu vedie na správny článok
- [ ] vráťte `auto_publish = FALSE`

## 9. Aktivácia

- [ ] `auto_publish = TRUE`
- [ ] `min_publish_date` = aktuálny dátum
- [ ] `daily_cap = 3`
- [ ] `max_per_run = 1`
- [ ] `batch_limit = 1`
- [ ] workflow aktivovaný
- [ ] prvý plánovaný beh prebehol bez chyby

## 10. Poverenie po prvom behu

Skontrolujte v NocoDB:

```text
SELECT status, COUNT(*) FROM social_posts GROUP BY status;
```

Očakávané stavy:

- `published` - úspešne publikované piny
- `ready` - návrhy čakajúce na publikovanie pri `auto_publish = FALSE`
- `failed` - chyby na preskúmanie

Skontrolujte `workflow_errors`:

```text
SELECT * FROM workflow_errors ORDER BY created_at DESC LIMIT 20;
```

Ak je `failed` alebo `workflow_errors` viac ako 0, pozrite si `docs/05-prompt-engineering-a-riesenie-problemov.md`.

## 11. Backfill archívu

- [ ] overte Zvid kredity a Buffer limity
- [ ] nastavte `min_publish_date` na začiatok archívu
- [ ] ponechajte `daily_cap = 3`, `max_per_run = 1`
- [ ] sledujte denný počet pinov
- [ ] po dokončení vráťte `min_publish_date` na aktuálny dátum

## 12. Rollback

| Situácia | Postup |
|---|---|
| zlý pin alebo board | deaktivujte workflow, opravte `boards`, riadok nastavte na `failed` |
| zlá šablóna | vráťte `zvid_template_id` na predchádzajúce ID |
| zlý prompt | vráťte predchádzajúcu bunku `system_prompt` z histórie Google Sheets |
| zaseknutý `rendering` | počkajte 30 minút alebo riadok manuálne prepnite na `failed` |
| výpadok Zvid | workflow nechajte bežať, po obnove sa riadky po TTL spracujú znova |
| výpadok Buffer | opravte credential alebo limit a spustite beh znova pre `failed` riadky |

## 13. Bezpečnostný checklist pred produkciou

- [ ] workflow neobsahuje reálne tajomstvá ani ID v zdrojovom súbore
- [ ] Google Sheets nie je verejne editovateľná
- [ ] NocoDB API token má minimálne práva
- [ ] `auto_publish` je `FALSE`, kým nemáte overený celý tok
- [ ] máte urobenú kópiu Google Sheets a export workflowu
- [ ] viete, kde sa zobrazujú `workflow_errors` a Slack alerty


---

## Rozšírený postup nasadenia z pôvodného README

## 9. Návod na nasadenie krok za krokom

Cieľom je funkčná inštalácia do približne 15 až 30 minút. Podrobný checklist je aj v `docs/04-nasadenie-krok-za-krokom.md`.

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
