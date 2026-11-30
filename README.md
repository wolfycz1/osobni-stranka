# Osobní stránka – Lukáš Hodoš

Responzivní a přístupná osobní webová stránka vytvořená v HTML a CSS podle standardu WCAG 2.2 AA.

**Nasazená verze:** https://wolfycz1.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `@media (min-width: 40em / 60em / 80em)` | Navigace se ze sloupce přeskupí do řádku a karty projektů se rozloží do dvou až tří sloupců aby se rozvržení přizpůsobilo šířce displeje bez vodorovného posouvání. |
| `@media (prefers-color-scheme: dark)` | Přepne CSS proměnné barev na tmavé pozadí a světlý text včetně posuvníků a banneru, aby stránka respektovala tmavý režim systému. |
| `@media (prefers-contrast: more)` | Nastaví kontrast na úroveň WCAG AAA, zesílí okraje a podtrhne odkazy bez pozadí a přechodů aby byl obsah čitelnější pro uživatele vyžadující vyšší kontrast. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Nastaví čistě černé pozadí, bílý text a žluté odkazy, aby zůstal zachován maximální kontrast i při tmavého režimu. |
| `@media (prefers-reduced-motion: reduce)` | Vypne plynulé scrollování, animaci karet i přechody odkazů aby pohyb na stránce nerušil uživatele citlivé na animace. |
| `@media (prefers-reduced-transparency: reduce)` | Nahradí poloprůhledné pozadí karet a rozostření plnou barvou aby byl text jasně čitelný. |
| `@media (forced-colors: active)` | Nastaví viditelné okraje karet, tabulky a focusu pomocí systémových barev aby zůstala struktura a ovládání přehledné v režimu vysokého kontrastu systému. |