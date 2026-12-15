# 03 - Zvid.io šablóna a rotácia 8 tém

> Anatómia 4:5 HTML/CSS šablóny 1080 x 1350 px, 5 textových polí, parsovanie zvýraznených slov, knižnica 8 inline SVG ikon, 8 farebných tém a algoritmus rotácie bez opakovania.

Súbory šablóny: [`templates/zvid/template-4x5-brand-card.html`](../templates/zvid/template-4x5-brand-card.html), [`icons-library.json`](../templates/zvid/icons-library.json), [`sample-render-payload.json`](../templates/zvid/sample-render-payload.json).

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
