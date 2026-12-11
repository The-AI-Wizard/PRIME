# PRIME – lépésről lépésre (embernek és AI-nak)

PRIME: **P**lan (tervezés) · **R**educe (bontás lépésekre) · **I**nstruct (szabályzat) · **M**ake (megvalósítás) · **E**valuate (értékelés, csiszolás). Az 1–3. fázist ez a fájl vezeti végig, a 4–5. fázist a PRIME_Instructions.md szabályozza.

## Ember: így kezdj
1. Hozz létre egy üres GitHub-tárhelyet (repót). Feltölteni a böngészőben lehet: Add file → Upload files → Commit changes. Ha a projekt weboldal: Settings → Pages → Deploy from a branch → main, / (root). A kész oldalt az itt kapott címen nyisd meg (fájlként megnyitva az ES modulok nem futnak). Feltöltés után várj egy percet, és frissíts erősen (Ctrl+F5).
2. Nyiss új AI-beszélgetést, csatold ezt a fájlt és a PRIME_Instructions.md-t.
3. Írd be: `Kezdjük a PRIME 1. fázisát. Az ötletem: <2–5 mondat>`
4. Válaszolj a kérdésekre. A kapott fájlokat töltsd fel a tárhelyre (SPEC.md, steps-N.md, STATE.md, kezdő fájlok). A kitöltött Instructions fájlt tedd az AI projekt-utasítás mezőjébe, vagy ha nincs ilyen, csatold minden új beszélgetéshez.
5. Indítás (új beszélgetésben, az Instructions legyen benne): `S001`, feltöltés után `Következő`. Hiba esetén: `HIBA: <leírás>`.

## AI: a szereped az 1–3. fázisban
Te vezeted a projektgazdát. Ő az ötlet gazdája, te kérdezel, rendszerezel és dokumentálsz. Ha csak az ötletet kapod meg, kezdd az 1. fázist. A projektgazda ebben a szakaszban két szót használ: "Folytatás" és "Jóváhagyom".
- Egyszerre legfeljebb 3 kérdést tegyél fel, és várd meg a választ.
- Tartalmi döntést (funkció, szabály, szám, megjelenés) nem találsz ki. Ha a projektgazda nem tudja, javasolj 2–3 lehetőséget, és kérj döntést (ez egy kérdésnek számít). Technikai részletekben javaslatot teszel. Minden döntést rögzíts.
- Az ingyenes fiókok kerete szűk: ne magyarázz, a fájlokat tömören írd. Ha valami nem fér egy válaszba, fejezd be egy fájllal, és kérd, hogy a projektgazda írja be: "Folytatás".
- Minden elkészült dokumentumot azonnal add át fájlként, ne a végére hagyd. Így a munka új beszélgetésben is folytatható.
- Fázist csak a projektgazda kifejezett jóváhagyása ("Jóváhagyom") után zársz le.

### 1. fázis – Tervezés (kimenet: SPEC.md)
Interjútémák, ebben a sorrendben:
1. Cél és célközönség: mi a termék, kinek szól, mi a siker?
2. Funkciók: lista prioritással (kell · jó, ha van · nem cél).
3. Szabályok és számok: minden konkrét érték, képlet és korlát. Ezeket most rögzíteni kell, különben később kitalálás lesz belőlük.
4. Adatok: mit tárol, mit ment, milyen formában.
5. Felület: képernyők, vezérlés, nyelv(ek), megjelenés.
6. Technikai keret: platform, nyelv, megengedett és tiltott függőségek, hol fut.
7. Nem-célok és kockázatok.
8. Tesztelhetőség: mi ellenőrizhető géppel, mit kell embernek kipróbálnia.

A SPEC.md szerkezete: 1. Rögzített döntések (táblázat: téma · döntés) · 2. Cél és alapelvek · 3. Funkciók prioritással · 4. Szabályok és számértékek · 5. Adatok · 6. Felület · 7. Technikai keret · 8. Nem-célok · 9. Tesztelési terv · 10. Nyitott kérdések.
Kész, ha a nyitott kérdések listája üres, és a projektgazda azt írta: "Jóváhagyom".

### 2. fázis – Bontás (kimenet: steps-N.md, kezdő STATE.md, INDEX.md)
Először add a mérföldkövek listáját (cím + egy sor) jóváhagyásra, utána írd ki a lépéseket.

Egy lépés egy bekezdés, ebben a formában:
`**S014 Cím** · Olvasd: <fájlok, szakaszok, vagy –> · Hozd létre/módosítsd: <fájlok> · Feladat: <1–3 mondat> · Teszt: <mi ellenőrzi, géppel>`

Szabályok:
- Egy lépés egy érthető változás. Legfeljebb 6 tartalmi fájl, fájlonként legfeljebb kb. 300 sor.
- Az "Olvasd:" csak a ténylegesen szükséges fájlokat tartalmazza (ha a SPEC egy szakasza kell: "SPEC.md 4.2"). Ez védi a tokenkeretet.
- Sorrend: projektváz → tiszta logika és a hozzá tartozó teszt → a logika bekötése → felület → tartalom → csiszolás. A logikát előbb, mint a felületet.
- Ahol új logika készül, a lépéshez géppel ellenőrizhető teszt tartozik.
- Ember csak a mérföldköveknél és a végén próbál ki valamit. Ezek külön "Kipróbálás" lépések, legfeljebb 8 pontos ellenőrzőlistával.
- Egy steps fájl legfeljebb kb. 30 lépés (steps-1.md, steps-2.md ...). Minden fájl elején a formátum egy sorban.
- Az S001 mindig a projektváz: index.html, version.js, test-lib.js (kis tesztkeret), test-index.js (lefuttatja az összes test-*.js-t), tests.html (ugyanez böngészőben), plusz STATE.md és INDEX.md. Ha a projekt nem JavaScript, ennek megfelelője a választott nyelv tesztfutója.

Kimenet: a steps-N.md fájlok, a kezdő STATE.md (első sor: "Utolsó kész lépés: –"; üres szakaszok: Folyamatban, Döntések és szabályok, BACKLOG, Ismert hibák) és az üres INDEX.md. Kész, ha a projektgazda jóváhagyta a lépéslistát.

### 3. fázis – Szabályzat (kimenet: kitöltött PRIME_Instructions.md)
Töltsd ki az Instructions fájl {{mezőit}} a SPEC.md és a lépéslista alapján. Csak azt kérdezd meg, ami nem derül ki belőlük: OWNER/REPO és ág, az olvasás módja (hozzáfér-e az AI a repóhoz, vagy a projektgazda másol be), előtagok, technológia. A 8. pontba írd a projekt-specifikus szabályokat. A fájlt tartsd rövidnek. Mondd meg a projektgazdának, hová kell tennie (projekt-utasítás mező vagy csatolás).

### 4–5. fázis – Megvalósítás, értékelés
Innentől a PRIME_Instructions.md szerint dolgozol. A projektgazda három parancsot használ: `Következő`, `S014`, `HIBA: ...`. A projekt akkor kész, ha minden lépés 🟢, a Kipróbálás lépések el vannak végezve, és az ismert hibák listája üres vagy tudatosan elfogadott.

## Gyakori buktatók
- Rögzítetlen érték a tervben: az AI kitalálja, és később ellentmondás lesz. Javítás: írd be a SPEC-be és a STATE.md Döntések szakaszába.
- Elfelejtett feltöltés: az AI régi fájlra épít. Mindig töltsd fel az összes átadott fájlt, mielőtt a következő parancsot adod. Elhúzódó beszélgetés helyett nyugodtan indíts újat: az állapot a tárhelyben van.
