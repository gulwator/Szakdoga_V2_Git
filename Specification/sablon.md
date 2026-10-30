# [Funkció vagy oldal neve]

**Form:** [Oldal vagy űrlap neve]

---

## Elérés és kilépés

**Elérés:**

- [Milyen felhasználó, honnan és milyen művelettel éri el az oldalt?]
- [Jogosultsági vagy láthatósági feltételek]

**Kilépés:**

- [Milyen művelettel lehet elhagyni az oldalt?]
- [Hová navigál a felhasználó az egyes műveletek után?]
- [Mi történik a nem mentett módosításokkal?]

---

## Fejléc

- **Cím:**
  - [A felületen megjelenő cím]
- **Műveleti gombok:**
  - **[Gomb neve]:**
    - Felirat: [A gomb felirata]
    - Engedélyezési feltétel: [Mikor aktív vagy inaktív?]
    - Működés: [Mi történik kattintáskor?]
    - Visszajelzés vagy megerősítés: [Ha szükséges]

---

## Navigáció

- **Láthatóság:** [Mikor és hol látható?]
- **Elemek:**
  - [Elem neve és felirata]
- **Működés:**
  - [Navigációs elem kiválasztásakor történő viselkedés]
  - [Aktív állapot és annak változásának feltétele]
  - [Görgetéshez vagy tartalomváltáshoz kapcsolódó viselkedés]

---

## Tartalom

[Röviden írd le az oldal felépítését, a tartalmi területeket és azok kapcsolatát.]

### [Szekció neve]

- **Cím:** [A szekció címe]
- **Leírás vagy súgószöveg:** [A megjelenő szöveg]
- **Kezdő vagy üres állapot:**
  - Megjelenés feltétele: [Mikor látható?]
  - Szöveg: [A megjelenő szöveg]
- **Tartalom és elemek:**
  - [Mező, lista, kártya vagy vezérlő neve]
    - Típus: [Szövegmező / választó / dátumválasztó / kapcsoló / egyéb]
    - Címke és súgó: [A megjelenő szöveg]
    - Alapértelmezett érték: [Érték vagy nincs]
    - Kötelező: [Igen / nem]
    - Megengedett értékek és korlátozások: [Típus, minimum, maximum, formátum]
    - Működés: [Felhasználói művelet és rendszerreakció]
    - Validációs üzenetek:
      - [A megjelenő hibaüzenet]
- **Műveleti gombok:**
  - **[Gomb neve]:** [Előfeltétel és kattintás utáni működés]
- **Rendezés és szűrés:** [Szabályok, ha vannak]
- **Állapotok:** [Betöltés, üres, sikeres, hiba, letiltott vagy egyéb állapot]

<!-- Másold le ezt a szekciót, ha az oldal több tartalmi szekcióból áll. -->

---

## Részletes működés

### [Funkció vagy interakció neve]

- **Kiinduló állapot:** [A művelet előtti állapot]
- **Művelet:** [Mit tesz a felhasználó?]
- **Eredmény:** [Mit változtat a rendszer?]
- **Szabályok és korlátozások:**
  - [Üzleti szabály]
  - [Jogosultsági, adat- vagy időbeli korlátozás]
  - **Visszajelzés:** [A felhasználónak megjelenő visszajelzés]

<!-- Másold le ezt a részt minden önálló funkcióhoz vagy fontos interakcióhoz. -->

---

## Validációk és hibaüzenetek

| Eset             | Feltétel             | Üzenet                   |
| ---------------- | -------------------- | ------------------------ |
| [Validáció neve] | [Mikor jelenik meg?] | [A megjelenő hibaüzenet] |

## Jogosultságok és adatfüggőségek

- **Jogosultság:** [Mely felhasználói szerepkörök érhetik el vagy módosíthatják?]
- **Adatforrások:** [Milyen meglévő adatokból vagy beállításokból dolgozik?]
- **Kapcsolódó adatok:** [Milyen más rekordokra vagy funkciókra van hatással?]
- **Törlés vagy módosítás korlátozásai:** [Mikor nem végezhető el a művelet?]

## Mentés és navigáció utáni viselkedés

- **Módosítás észlelése:** [Mikor számít az űrlap módosítottnak?]
- **Mentés:** [Mit ment, milyen visszajelzést ad, hová navigál?]
- **Elvetés vagy bezárás:** [Mi történik a nem mentett változtatásokkal?]
- **Hiba esetén:** [Megmaradnak-e a megadott adatok, és hogyan jelez a rendszer?]

## Megjegyzések

- [Nyitott kérdés, kapcsolódó specifikáció vagy egyéb fontos megjegyzés]
