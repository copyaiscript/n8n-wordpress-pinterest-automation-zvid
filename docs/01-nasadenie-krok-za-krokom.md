# 01 - Nasadenie krok za krokom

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

Ak je `failed` alebo `workflow_errors` viac ako 0, pozrite si `docs/03-riesenie-problemov.md`.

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
