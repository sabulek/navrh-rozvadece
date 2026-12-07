# Návrh rozvaděče

Webový program pro návrh domovních rozvaděčů (DBO) a jejich dokumentaci. Autor: Dámelektriku s.r.o.

Celý program je jeden soubor `index.html`. Nic se neinstaluje, stačí ho otevřít v prohlížeči.

## Co umí

- **Pohled na rozvaděč:** přístroje na DIN lištách ve stylu Noark, vodiče vedené lištovými kanály, hřebenové lišty 3F, svorkovnice N/PE a N můstky za chráničem.
- **Přehledové schéma:** jednopólové schéma, které se generuje automaticky z přístrojů, vodičů a lišt. Pod ním je tabulka vývodů (označení, přístroj, fáze, kabel, okruh).
- **Kontrola podle norem:**
  - zásuvkové a světelné okruhy bez proudového chrániče (ČSN 33 2000-4-41 ed. 3, čl. 411.3.3 a 411.3.4),
  - jistič větší než předřazený jistič,
  - přetížení chrániče,
  - chybějící hlavní vypínač nebo přepěťová ochrana.
- **Oteplení:** výpočet podle ČSN EN 61439-1 čl. 10.10.4.2. Ztráty přístrojů se počítají z RDF podle ČSN EN 61439-3 a výsledek Ptot se porovnává s Pe skříně.
- **Databáze skříní:** v Projektu jde vybrat skříň s katalogovým Pe (ABB UK636, Famatel ACQUA 3926-T, ETI ECT24PO). Výběr vyplní typ skříně, krytí a Pe.
- **Skříň podle štítku:** z fotky štítku nebo zadaného typu doplní Claude skříň, řady, moduly, krytí a Pe. Na GitHub Pages přes vlastní Claude API klíč (jen v zařízení, společný s Revizemi strojů) s vyhledáním katalogu na webu. Pe se přijme jen z databáze programu, ze štítku nebo ze skutečně nalezené stránky a uživatel ho potvrzuje. Na claude.ai bez klíče, ale bez hledání na webu.
- **Kusové ověření:** hodnoty z měřicího přístroje lze zadat i se znaménkem (`>999`, `< 0,1`, `≥20`). Pro vyhodnocení se použije číslo, do protokolu se vytiskne zadaný text. Měřicí přístroj se pamatuje jako výchozí pro nové zakázky, údaj o kalibraci je buď *datum kalibrace + č. KL*, nebo *platná do*.
- **Kompletní PDF:** v Projektu u tlačítka exportu je vidět, které listy se vynechají a proč (chybí Pe, chybí údaje kusové zkoušky).
- **Schéma bez hlavního vypínače:** když z přívodu jde víc chráničů paralelně (vstupy propojené mezi sebou), kreslí se jako odbočky z jedné přípojnice.
- **EU prohlášení o shodě:** podle NV 118/2016 Sb., NV 117/2016 Sb. a NV 481/2012 Sb. a norem ČSN EN IEC 61439-1 ed. 3 a ČSN EN 61439-3 ed. 2.
- **Výrobní štítek:** rozměr 100 × 62 mm, se značkou CE.
- **Popisky přístrojů:** ve skutečné šířce modulu, s fází barevně odlišenou.
- **Kompletní dokumentace:** jedno PDF obsahuje titulní list, prohlášení, schéma, pohled s rozpiskou, štítek a popisky.
- **Knihovna rozvaděčů:** na claude.ai je uložená v cloudu pod účtem uživatele. Jinde se ukládá do `localStorage` prohlížeče.
- **Sdílení mezi zařízeními:** rozvaděče se ukládají do **soukromého** repozitáře `sabulek/navrh-rozvadece-data` přes GitHub API. Na každém zařízení se v knihovně vlevo dole (Zapnout sdílení) zadá repozitář a Fine-grained token (Contents: Read and write jen pro tento repozitář; zůstává jen v `localStorage` zařízení). Veřejný repozitář aplikace odmítne. Seznam se obnovuje každou minutu, změny se ukládají asi 15 s po poslední úpravě. Když se verze na GitHubu mezitím změnila, nic se nepřepíše a aplikace nechá vybrat. Na claude.ai se používá knihovna pod účtem uživatele.

## Spuštění

- **Lokálně:** otevři `index.html` v prohlížeči.
- **GitHub Pages:** v repozitáři otevři Settings → Pages, jako zdroj zvol větev `main` a složku `/` (root).
- **Aplikace na iPhonu / iPadu:** po zapnutí GitHub Pages otevři `https://sabulek.github.io/navrh-rozvadece/` v Safari a dej **Sdílet → Přidat na plochu**. Program pak běží přes celou obrazovku s vlastní ikonou, funguje i bez signálu (`sw.js`) a PDF či JSON se ukládají přes systémové sdílení (Soubory, WhatsApp, e-mail). Knihovna rozvaděčů je uložená v zařízení a po zapnutí sdílení i v soukromém repozitáři.
- **claude.ai:** program běží i jako artefakt, kde má knihovnu v cloudu a ukládání souborů přes claude.ai.

## Uložené rozvaděče (soukromý repozitář `sabulek/navrh-rozvadece-data`)

- **Do tohoto veřejného repozitáře rozvaděče neukládej** – obsahují údaje zákazníků.
- Všechny rozvaděče se ukládají jako `.json` do složky `rozvadece/` v `sabulek/navrh-rozvadece-data`, žádná jiná složka se nepoužívá.
- Název souboru: `<označení>-<objekt nebo zákazník>.json` bez diakritiky a mezer, např. `RB1-Novak-Pardubice.json`.
- Jeden rozvaděč = jeden soubor. Při úpravě přepiš existující soubor, nevytvářej kopii ani nový PR pro stejný rozvaděč.
- Soubor musí jít otevřít tlačítkem **Otevřít .json** (formát níže).

## Formát projektu (JSON)

Tlačítky **Uložit .json** a **Otevřít .json** se rozvaděč ukládá a načítá. Stejný formát může připravit i jiný nástroj nebo AI agent.

```jsonc
{
  "v": 1,
  "name": "RP1 – chodba",               // název rozvaděče (rohové razítko)
  "job": "Rodinný dům – …",             // zakázka / objekt
  "place": "Adresa",
  "feed": "Přívod CYKY-J 4×10 …",       // text přívodu / sítě
  "firm": "Dámelektriku s.r.o.", "author": "Michal Sabol",
  "date": "1. 12. 2026", "dwg": "E-01", // datum a číslo výkresu
  "rows": 4, "cols": 18,                // počet řad a modulů v řadě
  "items": [                            // přístroje
    { "id": "i3", "k": "main3", "r": 1, "c": 1, "label": "QA1",
      "par": "32 A", "circ": "Hlavní vypínač", "cab": "CYKY-J 4×10", "pv": "" }
  ],
  "wires": [                            // vodiče mezi svorkami
    { "id": "w7", "a": { "id": "i3", "t": "b0" }, "b": { "id": "i9", "t": "b0" },
      "col": "L1", "cs": "6" }
  ],
  "combs": [                            // hřebenové lišty 3F
    { "id": "cb20", "r": 2, "c": 1, "w": 12 }
  ],
  "doc": {                              // údaje pro prohlášení a štítek
    "vc": "RP1-2024-001", "rok": "2024", "skrin": "ABB UK636 …", "pe": "54",
    "ip": "IP30", "tr": "II", "Icc": "6 kA", "sit": "TN-C-S", "dat": "15. 10. 2024",
    "mod": "18", "pcond": "20", "In": "", "cis": "", "ku": "",
    "typ": "DBO – rozvaděč pro obsluhu laiky", "inst": "vnitřní, zapuštěný",
    "adr": "…", "ico": "17433061", "misto": "…", "fce": "jednatel"
  },
  "seq": 60                             // čítač pro nová ID
}
```

### Typy přístrojů (`k`)

`mcb1`, `mcb2`, `mcb3` jistič · `rcbo` chránič s jističem · `rcd2`, `rcd4` proudový chránič · `main3` hlavní vypínač · `fuse3` pojistkový odpínač · `spd4` přepěťová ochrana · `km2`, `km4` stykač · `imp` impulsní relé · `tim` časové relé · `mon` hlídač fází · `kwh1`, `kwh3` elektroměr · `plc` · `psu` zdroj 24 V · `lamp` kontrolka · `sock` zásuvka na DIN · `dcsw`, `dcfuse`, `dcspd` FVE DC · `nbar`, `pebar` svorkovnice N/PE · `nfi` N můstek za chráničem · `bell` zvonkový transformátor · `blank` záslepka.

### Pravidla

- **Pozice:** `r` je řada (od 0), `c` je modul v řadě (od 0). Šířky přístrojů jsou v objektu `TYPES` v `index.html`.
- **Svorky:** `t0…tn` jsou horní, `b0…bn` spodní. U 4P chrániče je N na `t3` / `b3`.
- **Barvy vodičů (`col`):** `L1`, `L2`, `L3`, `N`, `PE`, `DCP`, `DCM`, `CTL`.
- **Průřez (`cs`):** v mm² jako text, například `"6"` nebo `"2.5"`.
- **Schéma** se skládá z fázových vodičů a lišt. Začíná hlavním vypínačem a pod ním se větví další přístroje.
- **Parametr `par`:** jmenovitý proud se z něj čte automaticky (`B16` → 16 A, `25A/30mA` → 25 A).
