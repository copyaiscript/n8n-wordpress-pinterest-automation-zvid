# 02 - Prompt engineering a Pinterest SEO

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
