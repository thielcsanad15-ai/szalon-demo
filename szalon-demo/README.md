# Szempilla- és szemöldökstúdió – demó weboldal

Egyoldalas, mobilbarát bemutató weboldal szépségszalonoknak. Külső függőség nélkül, egyetlen `index.html` fájlból áll (csak a betűtípus tölt be a Google Fontsból).

> **Demó:** a név, szövegek, árak és időpontok mintaadatok. Valós személy vagy vállalkozás adatai nem szerepelnek benne.

## Funkciók

- Reszponzív kialakítás, mobilmenü, alsó „Hívás / Időpontfoglalás" sáv telefonon
- Szolgáltatáskártyák árakkal és időtartamokkal
- Működő időpontfoglalási folyamat: szolgáltatás → nap (havi naptár) → szabad időpont → adatok → megerősítés
- A szabad idősávok a szolgáltatás hosszától függnek, a lefoglalt időpont foglalttá válik
- Naptárba mentés (.ics) a foglalás után
- Űrlap-ellenőrzés (név, e-mail, telefon, adatkezelési hozzájárulás)
- Adatkezelési tájékoztató ablak (minta szöveg)
- GYIK, galéria, vélemények helye

## Hogyan működik a foglalás?

A demóban a foglalás csak a böngészőben fut le, **nem küld e-mailt és nem ír valódi naptárba**.

Éles használathoz kösd össze egy foglalószolgáltatással (pl. Salonic): az `index.html` végén a `BOOKING_URL` változóba írd be a szalon foglalási oldalának címét. Ha ki van töltve, minden „Foglalás" gomb arra az oldalra visz.

```js
var BOOKING_URL = 'https://szalonneve.salonic.hu/';
```

## Mit kell kicserélni élesítés előtt?

- Név, szövegek, árak, időtartamok, nyitvatartás (`CONFIG` a script elején)
- Saját fotók a galériába és a bemutatkozáshoz
- Elérhetőség, térkép, közösségi média linkek
- Adatkezelési tájékoztató (jogi tartalom), impresszum
- A `<meta name="robots" content="noindex, nofollow">` sort töröld, ha az oldal éles és kereshető legyen

## Közzététel GitHub Pages-en

1. Hozz létre egy új repót a GitHubon, és töltsd fel az `index.html` és `README.md` fájlokat.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, mappa: `/ (root)` → **Save**.
3. Pár perc múlva az oldal a `https://FELHASZNALONEV.github.io/REPONEV/` címen érhető el.
