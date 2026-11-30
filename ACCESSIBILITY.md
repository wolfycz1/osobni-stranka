# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 Errors, 1 Contrast Error | 0 Errors, 0 Contrast Errors |
| Test klávesnicí | Celá stránka ovladatelná, viditelný focus i skip link | Celá stránka ovladatelná, viditelný focus i skip link |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nízký kontrast skip-linku v tmavém režimu (2,54:1) kvůli překlepu v názvu CSS proměnné (`--skip-color` místo `--skip-text`) | WAVE | `5c1ae02` | 1.4.3 |
| Odkazy v navigaci neměly zaručenou minimální klikací plochu | Ruční kontrola WCAG 2.2 | `648bfca` | 2.5.8 |
| Anglický výraz „unit“ v českém textu nebyl označen atributem `lang="en"` | Ruční kontrola a čtečka NVDA | `f7d49a6` | 3.1.2 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Přepnutí na tmavé pozadí, světlý text, tmavý banner i posuvníky | Ano |
| prefers-contrast: more | Kontrast na úrovni AAA, silnější okraje, podtržené odkazy (funkční i v kombinaci s tmavým režimem) | Ano |
| prefers-reduced-motion: reduce | Vypnutí plynulého scrollování, animace karet i přechodů odkazů | Ano |
| prefers-reduced-transparency: reduce | Nahrazení poloprůhledného pozadí karet a rozostření plnou barvou | Ano |
| forced-colors: active | Viditelné okraje karet, tabulky a focusu pomocí systémových barev | Ano |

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
| 1.1.1 | Non-text Content | A | Splněno | Obrázky projektů mají výstižný `alt`, dekorativní banner má prázdný `alt=""`. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na stránce není žádné audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video se zvukem. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na stránce není žádné video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na stránce není živé vysílání. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na stránce není žádné video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické prvky (`header`, `nav`, `main`, `section`, `article`, `footer`), hierarchie nadpisů `h1`–`h3` a tabulka s `caption` a `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí prvků v HTML odpovídá logickému pořadí čtení. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a odkazy nespoléhají na tvar, polohu ani barvu. |
| 1.3.4 | Orientation | AA | Splněno | Rozvržení funguje na výšku i na šířku bez uzamčení orientace. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na stránce není žádný formulář ani vstupní pole. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou předávány pouze barvou a odkazy jsou odlišeny podtržením a kontextem. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává žádný zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrast textu a odkazů splňuje minimálně 4,5:1 ve světlém i tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Velikosti jsou v `rem`, při zvětšení na 200 % nedochází ke ztrátě obsahu ani funkčnosti. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vykreslen přímo jako HTML text, nikoliv jako obrázek. |
| 1.4.10 | Reflow | AA | Splněno | Při přiblížení na 400 % nevzniká vodorovný posuvník a nic se neztrácí. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje karet, tabulky a obrys focusu mají kontrast alespoň 3:1. |
| 1.4.12 | Text Spacing | AA | Splněno | Při přepsání `line-height`, `letter-spacing` a `word-spacing` se text nepřekrývá ani neořezává. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Na stránce se nezobrazuje žádný dodatečný obsah při najetí myší nebo zaměření. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny odkazy a skip link lze ovládat pouze klávesnicí. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Fokus nikde neuvízne a lze se vrátit zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nepoužívá vlastní jednoznakové klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na stránce není žádný časový limit. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na stránce není žádný automaticky běžící ani aktualizovaný obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje žádný blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je funkční skip link „Přejít na obsah“ vedoucí na `#obsah`. |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný `<title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí focusu při procházení klávesnicí odpovídá vizuálnímu pořadí prvků. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Všechny odkazy mají popisný text srozumitelný i mimo kontext. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkovou prezentaci, nikoliv sadu více webových stránek. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`) jasně popisují obsah sekcí. |
| 2.4.7 | Focus Visible | AA | Splněno | Aktuální prvek je vždy výrazně označen pomocí `:focus-visible`. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevně ukotvené prvky, takže zaměřený prvek není nikdy zakrytý. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání nevyžaduje vícedotyková ani tažná gesta. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Standardní HTML odkazy se aktivují až při uvolnění tlačítka. |
| 2.5.3 | Label in Name | A | Splněno | Viditelné texty odkazů odpovídají jejich přístupnému názvu. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stránka nepoužívá ovládání pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na stránce není žádná funkce vyžadující přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci mají minimální rozměr 44×44 px (`2.75rem`) a ostatní odkazy jsou součástí řádkového textu s dostatečným rozestupem. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má nastaven atribut `<html lang="cs">`. |
| 3.1.2 | Language of Parts | AA | Splněno | Cizojazyčný výraz „unit“ je označen `<span lang="en">`, názvy technologií a projektů jsou vlastní jména. |
| 3.2.1 | On Focus | A | Splněno | Zaměření prvku nezpůsobuje neočekávanou změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Na stránce nejsou žádné vstupní prvky formuláře. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jednu stránku, navigace je v rámci celé stránky na stejném místě. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy na repozitáře i sekce používají jednotný styl a pojmenování. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neobsahuje opakující se mechanismy nápovědy napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na stránce nejsou žádná vstupní pole. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na stránce není žádný formulář. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní, finanční ani uživatelská data. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na stránce není žádný vícekrokový proces zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka nevyžaduje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity výhradně nativní sémantické HTML prvky (`a`, `nav`, `table`) s korektními atributy `aria-label` a `aria-labelledby`. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje dynamické stavové zprávy. |
