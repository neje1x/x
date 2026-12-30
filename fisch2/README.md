# 2DFish 2 (PRO)

Druga različica ribiške igre 2DFish. Vse je v eni datoteki: `index.html` (dvoklik in igraš, na računalniku ali telefonu).
Prva različica je nespremenjena v mapi `../fisch`; tam je tudi `README.md` z vsemi ribami, palicami, nalogami in opisom igre v dvoje.

Igraj na spletu: https://neje1x.github.io/x/fisch2/

## Kaj je novega (30.12.2026)

- **Brez pikslov**: slika je ostra v polni ločljivosti zaslona. Na novo so narisani tla, trava, drevesa, hišice, vulkan, pomoli, oblaki in logotip; ljudje, ribe in čoln imajo svetlobo in senco, voda pa odsev.
- **Nov videz oken in gumbov**: steklo, zaobljeni robovi, mehke sence.
- **Skok**, **salto** (še en skok v zraku) in **tek**.
- **Zvezdice**: vsak dan v igri jih je na vsakem otoku 8 v zraku. Ujameš jih s skokom, za vseh 8 je posebna nagrada.
- **Velike gobe** v Meglenici so trampolini.
- Trije novi dosežki: Skakač, Akrobat, Lovec na zvezde.
- V igri z več igralci vidiš tudi skoke drugih.
- **Kakovost slike** v nastavitvah (visoka, srednja, nizka). Če naprava ne dohaja, se zniža sama.

## Nove tipke

| | Sam ali prvi igralec | Drugi igralec (isti računalnik) | Telefon |
|---|---|---|---|
| Skok | W (sam tudi ▲) | . (pika) ali 0 na številčnici | ⤴ |
| Salto | skok še enkrat v zraku | enako | enako |
| Tek | Shift | – | – |

Dlje ko držiš skok, višje skočiš.

## Shranjevanje

Igra shranjuje pod svojim ključem `2dfish-2` (drugi igralec na istem računalniku `2dfish-2-2`). Ob prvem zagonu prebere napredek prve različice (`2dfish-1`), če je v istem brskalniku in na istem naslovu. Prve različice nikoli ne spremeni, zato sta napredka od takrat naprej ločena.

## Za razvijalca

- `velikost()` nastavi ločljivost: `KAKOVOST`, največ 2 piki na točko in največ 6 milijonov pik.
- `skoci()`, `korakSkoka(dt)` in stanje `zrak` (`z` višina, `v` hitrost, `n` kateri skok, `kot` salto, `stisk` počep).
- `krajZvezdice(otok, k)` določi mesta zvezdic iz dneva v igri, `poberiZvezdice()` jih pobere; pobrane so v `s.zvezde`.
- Pomočniki za risanje: `preliv`, `okroglo`, `svetleje`, `temneje`, `okvir`, `senca`, `ostro`.
- V sporočilu `s` med igralci je novo polje `z` (višina skoka).
