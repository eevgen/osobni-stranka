# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100/100, upozornění na časový limit při čištění mezipaměti | 100/100 při navigačním testu na desktopu, žádný neúspěšný audit přístupnosti |
| WAVE (Errors a Contrast Errors) | 0 chyb, 0 chyb kontrastu, 0 upozornění | 0 chyb, 0 chyb kontrastu, 0 upozornění (jádro rozšíření WAVE 3.3.4.0) |
| Nu HTML Checker | 0 chyb, 0 varování | 0 chyb, 0 varování (místní Nu Html Checker 26.11.28) |
| Test klávesnicí | Tab a Shift+Tab prošly všemi osmi odkazy, fokus byl viditelný. Enter na odkazu Přejít na obsah přesunul fokus do hlavního obsahu. Enter na odkazu Kontakt posunul stránku na sekci Kontakt. | Tab prošel všemi osmi odkazy s viditelným fokusem. Při šířce 320 CSS px odkaz Přejít na obsah zůstal mimo nadpis a Enter přesunul fokus do hlavního obsahu. |

### Ruční test s VoiceOverem

V Safari jsem pomocí VoiceOveru ověřil, že se přečte hlavní nadpis a úvodní text.
U tabulky dovedností VoiceOver oznámil její název, záhlaví sloupců a obsah
ověřeného řádku.

### Ruční test zvětšení a rozestupů textu

- Při výchozí šířce 1 280 CSS px jsem v Chrome DevTools emuloval podmínky
  zvětšení na 200 % (640 × 360 CSS px) a 400 % (320 × 180 CSS px).
  Rozložení se přizpůsobilo, tabulka zůstala v okně a vodorovný posuvník
  se neobjevil. Výsledek následně potvrdila ruční kontrola při skutečném
  zvětšení na 200 % i 400 % přímo v nabídce Chrome.
- Samostatně jsem zvětšil text ze 16 na 32 CSS px pomocí dočasného přepisu
  velikosti písma. Text zůstal čitelný a všech osm odkazů bylo dosažitelných
  klávesou Tab. Po ustálení posunu stránky byl fokus viditelný.
- Při 1 280 a 320 CSS px jsem současně nastavil výšku řádku na 1,5násobek
  velikosti písma, mezeru za odstavcem na 2em, mezi písmeny na 0,12em
  a mezi slovy na 0,16em. Text se vešel do okna bez ořezu či vodorovného
  posunu. Při šířce 320 CSS px zůstaly všechny odkazy dosažitelné tabulátorem.

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Graf akcie nemá textový ekvivalent hodnot ani trendu. | Strom přístupnosti obsahuje jen „Graf vývoje ceny akcie“, hodnoty jsou pouze v obrázku. | `84568ab` přidal popis trendu propojený s grafem a tabulku změn ceny. | 1.1.1 |
| Sedm běžných odkazů má aktivní oblast vysokou 18,5 CSS px. | V DevTools při šířkách 320, 640 a 1 280 CSS px. Cíle splnily výjimku díky rozestupům. Při těchto rozměrech se kruhy o průměru 24 CSS px nepřekrývaly. | `53439e1` zvětšil aktivní plochy běžných odkazů alespoň na 24 × 24 CSS px. | 2.5.8 (splněno díky rozestupům) |
| Odkaz Přejít na obsah po prvním stisku Tab zakryje část hlavního nadpisu. | Při šířce 320 CSS px překrýval první řádek nadpisu. Esc překrytí neodstranil. | `dba8649` umístil odkaz do běžného toku před hlavičku a zachoval přesun fokusu do `main`. | Pozorování použitelnosti |

Opravu přesunu fokusu do hlavního obsahu už obsahuje `6054fb9`. Při
kontrolní reprodukci bez atributu `tabindex="-1"` se po Enter změnil fragment na
`#obsah` a aktivním prvkem zůstal `body`. S atributem dostal fokus `main`.

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| `min-width` (40em, 60em a 80em) | Rozložení jsem ověřil při šířce 320 px a kolem všech tří bodů zlomu. Podle šířky se měnilo uspořádání navigace, počet sloupců s kartami a maximální šířka stránky. [PR č. 2](https://github.com/eevgen/osobni-stranka/pull/2) | Ano |
| `prefers-color-scheme: dark` | Ve světlém i tmavém režimu jsem v Chrome DevTools ověřil barvy pozadí, textu, odkazů a okrajů. Rámeček fokusu byl viditelný v obou režimech. [PR č. 3](https://github.com/eevgen/osobni-stranka/pull/3) | Ano |
| `prefers-contrast: more` | Ve světlém i tmavém režimu byly v Chrome DevTools výraznější okraje, rámeček fokusu a podtržení odkazů. [PR č. 4](https://github.com/eevgen/osobni-stranka/pull/4) | Ano |
| `prefers-reduced-motion: reduce` | V běžném režimu se po načtení spustila animace všech tří karet (220 ms), odsazení podtržení se při najetí měnilo plynule (160 ms) a odkaz Kontakt v menu plynule posunul stránku. Po přenačtení v režimu `reduce` se animace karet vypnula, odsazení podtržení se změnilo okamžitě a odkaz přeskočil přímo na sekci Kontakt. | Ano |
| `prefers-reduced-transparency: reduce` | Ruční kontrola v obou schématech potvrdila změnu `backdrop-filter` z `blur(0.5rem)` na `none`. Vypočtená barva pozadí karty byla ve světlém schématu `rgb(255, 255, 255)` a v tmavém `rgb(23, 26, 31)`. V obou případech bylo pozadí neprůhledné. | Ano |
| `forced-colors: active` | Karty i buňky tabulky měly viditelné černé okraje a všech osm odkazů bylo podtržených. Po stisknutí Tab měl odkaz Přejít na obsah a poté odkaz O mně viditelný černý rámeček fokusu o šířce 4 px. | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

U každého kritéria nahraďte TODO. Ve sloupci Stav ponechte jedno ze tří slov:

- **Splněno**: do posledního sloupce napište, kde a jak (například „všechny obrázky mají alt“).
- **Nevztahuje se**: do posledního sloupce napište, proč (například „na stránce není video“).
- **Nesplněno**: kritérium opravte a stav změňte. V odevzdané verzi nesmí zůstat žádné
  Nesplněno ani TODO.

Kritéria označená „nové“ přibyla ve verzi 2.2.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky mají popisné alternativní texty. Graf má připojený popis trendu a vedle něj tabulku se čtyřmi změnami ceny. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka obsahuje statické obrázky. Audio ani video na stránce není. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není předtočené video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není předtočené synchronizované médium. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živý přenos. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není předtočené video vyžadující audiopopis. |
| 1.3.1 | Info and Relationships | A | Splněno | Hierarchie H1–H3, pojmenované sekce, navigace a hlavní obsah jsou vyznačené v HTML. VoiceOver oznámil název tabulky, záhlaví a obsah ověřeného řádku. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí nadpisů, karet, dovedností a kontaktů v HTML odpovídalo pořadí při zobrazení v jednom i více sloupcích. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Odkazy a pokyny mají textové popisky a lze je poznat podle názvu. |
| 1.3.4 | Orientation | AA | Splněno | Obsah se zobrazil na výšku při 320 × 640 CSS px i na šířku při 320 × 180 CSS px. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka nemá vstupní pole pro údaje o uživateli. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtržené. Trend grafu je popsán slovy a tabulka rozlišuje růst a pokles znaménky + a −. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Ze zjištěných barev textu, odkazů a jejich pozadí vyšel ve světlém i tmavém schématu včetně vyššího kontrastu nejnižší poměr 6,93 : 1. |
| 1.4.4 | Resize Text | AA | Splněno | Při zvětšení textu ze 16 na 32 CSS px zůstal obsah čitelný a všech osm odkazů dostupných. |
| 1.4.5 | Images of Text | AA | Splněno | Obsah je zapsaný jako text HTML. Snímek Clipny a graf obsahují další vizuální informace. Trend a hlavní hodnoty grafu jsou dostupné i jako upravitelný text a tabulka. |
| 1.4.10 | Reflow | AA | Splněno | Při 320 CSS px se navigace a karty složily do jednoho sloupce. Tabulka se vešla bez vodorovného posunu. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet a buněk a rámečky fokusu měly ve světlé i tmavé variantě včetně vyššího kontrastu proti sousedním plochám poměr nejméně 3,42 : 1. K grafu je dostupný textový ekvivalent. |
| 1.4.12 | Text Spacing | AA | Splněno | Při současné změně všech čtyř rozestupů zůstal text čitelný a odkazy ovladatelné při šířce 320 CSS px. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při najetí se mění jen odsazení podtržení. Fokus žádný doplňkový obsah nezobrazuje. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Odkazy jsou dosažitelné klávesou Tab. Enter na odkazu pro přeskočení a v menu provedl očekávanou navigaci. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Tab a Shift+Tab prošly menu, odkazy v hlavním obsahu i kontakty bez pasti. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nemá vlastní klávesové zkratky tvořené jedním znakem. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity pro uživatele. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Úvodní animace karet trvá 220 ms a stránka nemá automaticky se aktualizující obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | CSS animace pouze posouvá karty a mění odsazení podtržení odkazů. Stránka nemá blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | První Tab přesune fokus na odkaz Přejít na obsah. Enter přesune fokus do hlavního obsahu a další Tab na první odkaz v něm. |
| 2.4.2 | Page Titled | A | Splněno | Titulek „Yevhen Kalenichenko – osobní stránka“ označuje osobu i účel stránky. |
| 2.4.3 | Focus Order | A | Splněno | Tab prochází přeskočení, menu, projekt a kontakty v pořadí obsahu. Shift+Tab prochází odkazy opačně. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Odkazy uvádějí názvy cílových sekcí a konkrétní projekt nebo profil. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Portfolio tvoří jediná stránka se sekcemi. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy označují úvod, projekty, dovednosti a kontakt. Záhlaví tabulky popisují obsah sloupců. |
| 2.4.7 | Focus Visible | AA | Splněno | Všech osm odkazů mělo při průchodu tabulátorem viditelný rámeček. V emulaci vynucených barev měl ověřený rámeček 4 px. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Při průchodu klávesnicí byl fokusovaný odkaz po ustálení posunu viditelný při běžné šířce, při dvojnásobném textu i při šířce 320 CSS px. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícebodová gesta ani pohyb ukazatele po určité dráze. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy používají běžnou aktivaci kliknutím. Stránka nepřidává akce při stisku ukazatele. |
| 2.5.3 | Label in Name | A | Splněno | Názvy všech osmi odkazů ve stromu přístupnosti odpovídají jejich viditelným textům. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání stránky není vázané na pohyb zařízení nebo uživatele. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nemá ovládání přetažením. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Před úpravou menší cíle splnily výjimku rozestupů. Po úpravě mělo všech osm cílů alespoň 24 × 24 CSS px při šířkách 320, 640 a 1 280 CSS px. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element stránky má `lang="cs"` a hlavní text je česky. |
| 3.1.2 | Language of Parts | AA | Splněno | Text HTML i alternativní texty jsou česky a dědí `lang="cs"`. Názvy produktů a technologií jsou vlastní názvy nebo technické termíny. Popisky období z grafu jsou v tabulce česky. |
| 3.2.1 | On Focus | A | Splněno | Při pouhém přechodu fokusu přes všech osm odkazů se stránka ani aktivní kotva nezměnila. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá vstupy měnící nastavení nebo kontext. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Portfolio tvoří jediná stránka s jedním hlavním menu. |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Portfolio tvoří jediná stránka bez opakovaných ovládacích prvků na více stránkách. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Portfolio tvoří jediná stránka bez opakovaného mechanismu nápovědy. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka nemá formulář ani chybové hlášky vstupu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka nevyžaduje zadávání údajů. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neověřuje žádné uživatelské vstupy. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka nemá právní nebo finanční transakce ani odesílání uživatelských dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka nemá proces s opakovaným zadáváním údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nemá přihlašování. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Osm nativních odkazů má v Chrome stromu přístupnosti roli odkazu a čitelný název. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje dynamické stavové zprávy. |
