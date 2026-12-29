# 🎣 2DFish

2D ribiška igra v pikslih po zgledu igre Fisch z Robloxa. Vse je narisano in napisano na novo, brez slik ali zvokov iz izvirne igre.

- **Igraj na spletu:** https://neje1x.github.io/x/fisch/
- **GitHub:** https://github.com/neje1x/x/tree/main/fisch
- **Zagon:** dvakrat klikni `index.html`. Namestitev in strežnik nista potrebna.
- **Naprave:** računalnik in telefon, v sodobnem brskalniku.
- **Jezika:** slovenščina in angleščina.
- **Cilj igre:** dobiti najboljšo palico, **Palico vrtinca** za 1.000.000 €.

V številkah: 111 rib (95 v morju, 16 v jamah), 11 palic, 11 urokov, 8 otokov, 8 jam, 89 nalog otočanov, 37 dosežkov.

## Kazalo

1. [Zgodovina](#1-zgodovina)
2. [Kako se igra](#2-kako-se-igra)
3. [Svet](#3-svet)
4. [Palice, uroki in vabe](#4-palice-uroki-in-vabe)
5. [Ribe](#5-ribe)
6. [Naloge in dosežki](#6-naloge-in-dosežki)
7. [Napredek in oprema](#7-napredek-in-oprema)
8. [Igra v več](#8-igra-v-več)
9. [Slika in zvok](#9-slika-in-zvok)
10. [Tehnična specifikacija](#10-tehnična-specifikacija)
11. [Preizkusi in znane stvari](#11-preizkusi-in-znane-stvari)

## 1. Zgodovina

Vse je nastalo 29. 12. 2026. Ura pove, kdaj je prišla želja.

| Ura | Želja | Kaj je nastalo |
|---|---|---|
| 12:03 | 2D različica igre Fisch, v HTML | Prva različica: met, stresanje, boj z ribo, 34 rib, 4 območja, 6 palic, vabe, mutacije, čoln, dan in noč, vreme, knjiga rib, stopnje |
| 12:12 | Slovenščina in angleščina, več otokov, cilj je najboljša palica | Dva jezika, 7 otokov, 8 območij, 70 rib, Zvezdna palica |
| 12:17 | Bolj v pikslih, strički naj ne bodo kvadratasti | Svet v pikslih, okrogli strički |
| 12:21 | Nebo naj ne bo v pikslih | Nebo ima svoje gladko platno |
| 12:22 | Lepša imena otokov | Galebji pristan, Koralija, Mrazovec, Meglenica, Žarogor, Stara Atlantida, Zvezdograd |
| 12:24 | Milijon za testiranje | Testni trik: 5 hitrih klikov na denar |
| 12:33 | Hitrost napredka in moči palic, sproščujoča glasba | Vsaka palica (razen lesene) ima svojo moč, glasba nastaja sproti |
| 12:43 | Podvodni vrtinec z najboljšo palico za milijon in težko ribo | Srce vrtinca, Palica vrtinca, velika riba Varuh vrtinca |
| 12:53 | Palice ob drevesih in skalah, ne v trgovini; bolj raznoliki otoki; uroki | Palice stojijo po otokih, novi reliefi in okras, oltarji in uroki |
| 13:13 | Bolj gladka riba v boju | Riba mehko pospešuje in zavira |
| 13:15 | V vrtincu 100 % možnosti za zahtevano ribo | Varuh vrtinca je prijel ob vsakem metu, dokler ni bil ujet |
| 13:46 | Odstrani zadnjega bossa, dodaj igro v več | Varuh vrtinca odstranjen, palica stane samo še denar; igra v več na enem računalniku in po spletu |
| 14:19 | Sposobnosti palic, igra v več | Sposobnost na tipki F, začetni zaslon, pomoč prijatelju, tekma za 3 minute |
| 15:25–15:42 | Izboljšaj na vseh ravneh, nove stvari, nagrade, naloge, ikona, logotip, smešni in strašljivi zvoki | Velika nadgradnja: 95 rib, 8 otočanov s 40 nalogami, dnevne naloge, 28 dosežkov, talenti, ljubljenčki, videz, akvarij, kuhanje, naročila, kolo sreče, zemljevidi zaklada, 5 dogodkov na morju, oprema čolna, slogi glasbe, ples, fotografija, prenos igre s kodo |
| 17:58 | Prestavi v ta repozitorij | Igra je v mapi `fisch` |
| 19:00 | Več nalog | 80 nalog, pogodbe brez konca, tedenske naloge, 34 dosežkov |
| 19:04 | Večji otoki in jama | Daljši otoki, tabori, 8 jam z uganko, rudo in zakladom, 16 jamskih rib; skupaj 111 rib, 89 nalog, 37 dosežkov |
| 19:59 | Pojdi čez napake | 6 popravkov (spodaj) |
| 23:27 | Objavi | Prva objava na GitHubu |

### Popravki ob pregledu napak

1. Po gumbu »Nova igra« tri vabe niso delale (»undefined«), kupljena vaba pa se je izgubila.
2. Mavrica je ostala ponoči, zvezdni dež pa podnevi.
3. Zemljevid je v jami kazal napačno razdaljo in smer do dogodka na morju.
4. Začeta melodija v jami se je ob novem dnevu štela k novi melodiji.
5. Ob večkratnem pritisku na ploščo so se melodije prekrivale.
6. Pokvarjeno sporočilo z darilom bi lahko pokvarilo nahrbtnik.

## 2. Kako se igra

1. **Met:** drži preslednico (ali miško oziroma prst) in spusti. Nad 93 % moči je met popoln: +30 % sreče.
2. **Čakanje:** pritiskaj STRESI!, vsak pritisk skrajša čakanje za 2 sekundi.
3. **Boj:** z držanjem premikaš belo polje. Dokler je riba v njem, se črta polni; zunaj polja pada. Pri 100 % je riba tvoja, pri 0 % pobegne.
4. **Prodaja:** ribe prodaš na odkupu, z denarjem kupiš boljše palice in opremo.

Če riba ves boj ne zapusti polja, je ulov popoln (1,5-krat več XP). Prva riba svoje vrste da dvakrat več XP. Niz ulovov brez pobega poveča srečo za 2 % na ribo, največ za 50 %.

### Tipke

| Tipka | Kaj naredi |
|---|---|
| A D ali ◀ ▶ | hoja in plovba |
| preslednica | met, stresanje, boj |
| E | pogovor in dejanja |
| F | sposobnost palice (ali pomoč prijatelju) |
| R | potegni trnek nazaj |
| Q | mahanje |
| T / G / P | ples / pobožaj ljubljenčka / fotografija |
| N / M | glasba / zvoki |
| 1–7 | nahrbtnik, knjiga, cilj, skupaj, naloge, zemljevid, nastavitve |
| Esc | zapri okno |

Na telefonu so na zaslonu gumbi za hojo in dejanja.

## 3. Svet

Dan traja 8 minut. Vsa morja so v isti vrsti od leve proti desni. V Srce vrtinca prideš tako, da se s čolnom potopiš v vrtinec na Zvezdnem morju.

| # | Otok | Morje | Jama | Otočan z nalogami | Oltar |
|---|---|---|---|---|---|
| 1 | Galebji pristan / Gull Harbour | Domača obala | Galebja votlina / Gull Grotto | Ribič Miha |  |
| 2 | Koralija / Coralia | Koralni zaliv | Biserna jama / Pearl Cave | Koralna Kaja | da |
| 3 | Mrazovec / Frostpeak | Ledeno morje | Ledena dvorana / Ice Hall | Polarnik Bor |  |
| 4 | Meglenica / Mistmoor | Močvirje | Čarovničina luknja / Witch's Hollow | Čarovnica Meta | da |
| 5 | Žarogor / Emberfall | Ognjeno morje | Ognjeni rov / Fire Tunnel | Kovač Vulko |  |
| 6 | Stara Atlantida / Old Atlantis | Potopljeno mesto | Kraljeva grobnica / King's Tomb | Arheologinja Ada | da |
| 7 | Zvezdograd / Starhaven | Zvezdno morje | Kristalna votlina / Crystal Cavern | Zvezdogled Jaka | da |
| 8 | Srce vrtinca / Heart of the Maelstrom | Podvodni vrtinec | Srce globine / Heart of the Deep | Potapljač Žan | da |

Morje **Brezno** nima otoka; leži med Ledenim morjem in Močvirjem. Na vsakem otoku so odkup, trgovina, otočan z nalogami, jama in tabor, kjer ob ognju počakaš do noči ali jutra. Vsak dan v igri je na vsakem otoku zakopan en zaklad.

### Jame

- **Uganka:** plošča zaigra melodijo (4 toni, od petega otoka naprej 5). Ponovi jo z udarci po štirih kristalih in odprejo se skrivna vrata z zakladom. Melodija je vsak dan v igri druga.
- **Ruda:** dve nahajališči na dan v igri, 12 % možnosti za čarobni kamen.
- **Podzemno jezero:** tu živijo jamske ribe, ki jih v morju ni.

### Vreme

| Vreme | Sreča | Prijem | Posebnost |
|---|---|---|---|
| ☀️ Jasno | +0 % | × 1 |  |
| 🌧️ Dež | +10 % | × 1,35 |  |
| 🌫️ Megla | +50 % | × 1 |  |
| ⛈️ Nevihta | +70 % | × 1,2 |  |
| 🌈 Mavrica | +50 % | × 1,15 | samo podnevi, 2-krat več mutacij |
| 🌠 Zvezdni dež | +80 % | × 1,1 | samo ponoči, 3-krat več mutacij |

### Dogodki na morju

Pojavijo se približno na eno do dve minuti in trajajo do 90 sekund. Ujameš jih tako, da vržeš trnek vanje.

| Dogodek | Kaj naredi |
|---|---|
| 🐟 Jata rib / School of fish | ribe primejo hitreje in so redkejše |
| 🧰 Plavajoča skrinja / Floating chest | zadeni jo s trnkom |
| 🦈 Velika senca / Giant shadow | zagotovo epska ali boljša riba |
| 🍾 Steklenica s sporočilom / Message in a bottle | v njej je zemljevid zaklada, ujemi jo |
| 👻 Ladja duhov / Ghost ship | vrzi trnek nanjo, če si upaš (samo ponoči) |

## 4. Palice, uroki in vabe

Palice niso v trgovini: stojijo po otokih ob drevesih in skalah.

| # | Palica | Cena | Kje stoji | Sreča | Hitrost prijema | Nadzor | Največja teža | Napredek |
|---|---|---|---|---|---|---|---|---|
| 0 | Lesena palica / Wooden Rod | na začetku |  | 0 % | × 1 | +0 | 15 kg | +0 % |
| 1 | Bambusova palica / Bamboo Rod | 150 € | Galebji pristan, ob palmi | 20 % | × 1,15 | +3 | 30 kg | +5 % |
| 2 | Karbonska palica / Carbon Rod | 800 € | Galebji pristan, ob skali pri svetilniku | 50 % | × 1,3 | +6 | 90 kg | +10 % |
| 3 | Koralna palica / Coral Rod | 3000 € | Koralija, ob skali na hribu | 100 % | × 1,5 | +8 | 250 kg | +15 % |
| 4 | Ledena palica / Ice Rod | 11.000 € | Mrazovec, ob ledeniku na vrhu | 180 % | × 1,8 | +11 | 1000 kg | +20 % |
| 5 | Palica globin / Rod of the Depths | 40.000 € | Mrazovec, ob smreki | 320 % | × 2,2 | +15 | 10.000 kg | +30 % |
| 6 | Močvirska palica / Swamp Rod | 75.000 € | Meglenica, ob starem drevesu | 400 % | × 2,4 | +17 | 15.000 kg | +40 % |
| 7 | Vulkanska palica / Volcano Rod | 160.000 € | Žarogor, ob žareči skali | 500 % | × 2,7 | +19 | 20.000 kg | +50 % |
| 8 | Pozejdonova palica / Poseidon's Rod | 320.000 € | Stara Atlantida, ob skali v templju | 630 % | × 3 | +21 | 30.000 kg | +70 % |
| 9 | Zvezdna palica / Star Rod | 600.000 € | Zvezdograd, ob kristalu na hribu (pogoj: 40 vrst rib) | 900 % | × 4 | +25 | 100.000 kg | +100 % |
| 10 | Palica vrtinca / Maelstrom Rod | 1.000.000 € | Srce vrtinca, ob skali pri potopljeni ladji | 1200 % | × 5 | +30 | 1.000.000 kg | +150 % |

### Moči in sposobnosti

| Palica | Moč (deluje sama) | Sposobnost (tipka F) | Polnjenje |
|---|---|---|---|
| Lesena palica | – | **Poteg**: napolni 10 % črte | 12 s |
| Bambusova palica | **Dober začetek**: Boj začneš s pol polno črto. | **Upogib**: belo polje je 4 s pol večje | 15 s |
| Karbonska palica | **Mirna roka**: Ko riba uide iz polja, črta pada pol počasneje. | **Jekleni prijem**: črta 5 s ne more padati | 15 s |
| Koralna palica | **Dvojni ulov**: 20 % možnosti, da ujameš dve ribi naenkrat. | **Klic jate**: ta ulov bo zagotovo dvojni | 35 s |
| Ledena palica | **Zamrznitev**: Vsake 3 sekunde ribo zamrzne za 1 sekundo. | **Ledena ječa**: ribo zamrzne za 3 s, črta takrat ne pada | 15 s |
| Palica globin | **Druga priložnost**: Če bi riba pobegnila, dobiš enkrat na boj še eno priložnost. | **Magnet globin**: polje 3 s samo sledi ribi | 17 s |
| Močvirska palica | **Strup**: Zastrupljena riba plava skoraj pol počasneje. | **Strupeni oblak**: riba je 6 s zelo počasna, črta takrat ne pada | 15 s |
| Vulkanska palica | **Izbruh**: Vsaki 2 sekundi izbruh lave napolni 12 % črte. | **Lavna bomba**: napolni 30 % črte | 14 s |
| Pozejdonova palica | **Blagoslov morja**: Trikrat več posebnih rib in 30 % možnosti za dvojni ulov. | **Trizob**: napolni 25 % črte in 2 s sledi ribi | 14 s |
| Zvezdna palica | **Moč zvezd**: Vsake 1,5 sekunde zvezda ribo ustavi in napolni 15 % črte. Vsaka peta riba je lahko zvezdna in vredna 12-krat več! | **Zvezdni dež**: napolni 35 % črte in ribo ustavi za 2 s | 13 s |
| Palica vrtinca | **Veliki vrtinec**: Vsako sekundo vrtinec ribo ustavi in napolni 18 % črte. Pol ulovov je dvojnih, vsaka četrta riba pa je lahko zvezdna! | **Vsrkaj**: vrtinec napolni 60 % črte | 12 s |

### Uroki

Čarobni kamen 🔮 stane 2.500 €, najdeš pa ga tudi ob 6 % ulovov, v zakladih in kot nagrado. Palico začaraš pri oltarju; vsaka ima lahko en urok.

| Urok | Učinek | Možnost |
|---|---|---|
| Hitri prijem / Swift | ribe primejo 30 % hitreje | 16,4 % |
| Srečna roka / Lucky | sreča +60 % | 16,4 % |
| Močna vrvica / Strong Line | zmore 3-krat težje ribe | 13,6 % |
| Mirna voda / Calm Water | nadzor +6 | 13,6 % |
| Urno navijanje / Quick Reel | hitrost napredka +30 % | 10,9 % |
| Modrost / Wisdom | dvakrat več XP | 9,1 % |
| Bogastvo / Wealth | ribe so vredne 30 % več | 6,4 % |
| Čudežna voda / Wonder Water | dvakrat več posebnih rib | 5,5 % |
| Dvojčka / Twins | dvojni ulov +20 % | 4,5 % |
| Zmajeva moč / Dragon Power | hitrost napredka +60 %, nadzor +8 | 2,7 % |
| BOŽANSKI UROK / DIVINE | sreča +200 %, prijem +50 %, napredek +60 %, dvojni ulov +20 % | 0,9 % |

### Vabe

| Vaba | Cena za 10 | Sreča | Prijem | Posebnost |
|---|---|---|---|---|
| Črv / Worm | 20 € | +10 % | × 1,4 |  |
| Kozica / Shrimp | 90 € | +60 % | × 1,3 |  |
| Svetleča vaba / Glowing Bait | 500 € | +200 % | × 1,2 |  |
| Velika vaba / Big Bait | 1500 € | +80 % | × 1,1 | privabi težje ribe |
| Magnet za zaklade / Treasure Magnet | 2500 € | +50 % | × 1,2 | med bojem 4-krat pogosteje najdeš zaklad |
| Zvezdni prah / Stardust | 4000 € | +120 % | × 1,2 | 3-krat več posebnih rib |

## 5. Ribe

| Redkost | Angleško | Teža pri žrebu | XP | Točke v tekmi |
|---|---|---|---|---|
| Navadna | Common | 100 | 8 | 1 |
| Nenavadna | Uncommon | 50 | 15 | 2 |
| Redka | Rare | 20 | 35 | 4 |
| Epska | Epic | 7 | 80 | 8 |
| Legendarna | Legendary | 2 | 200 | 16 |
| Mitska | Mythic | 0,5 | 500 | 30 |
| Skrivna | Secret | 0,1 | 1500 | 60 |

Sreča poveča možnost redkih rib: `teža × (1 + sreča × redkost × 0,6)`, pri čemer je redkost 0 za navadno in 6 za skrivno.

### Mutacije

Možnost je `(7 % + sreča × 2 %) × bonusi`, največ 80 %.

| Mutacija | Vrednost | Teža pri žrebu |
|---|---|---|
| Albino / Albino | × 1,5 | 40 |
| Sijoča / Shiny | × 2 | 30 |
| Velikanka / Giant | × 1,2 (in 2,2-krat težja) | 18 |
| Zlata / Golden | × 4 | 9 |
| Mavrična / Rainbow | × 8 | 3 |
| Zvezdna / Stellar | × 12 | samo z močjo palice |

### Domača obala / Home Shore (14)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Star škorenj | Old Boot | Navadna | 0,5–1,5 kg | 1 € | 1 |  |
| Sardela | Sardine | Navadna | 0,1–0,4 kg | 25 € | 1 |  |
| Skuša | Mackerel | Navadna | 0,3–1,2 kg | 10 € | 2 |  |
| Cipelj | Mullet | Navadna | 0,5–2,5 kg | 6 € | 2 |  |
| Morski ježek | Sea Urchin | Navadna | 0,2–0,8 kg | 14 € | 2 |  |
| Orada | Sea Bream | Nenavadna | 0,5–4 kg | 11 € | 3 |  |
| Brancin | Sea Bass | Nenavadna | 1–6 kg | 9 € | 3 |  |
| Velika kozica | Jumbo Shrimp | Nenavadna | 0,2–1 kg | 45 € | 3 |  |
| Sipa | Cuttlefish | Redka | 0,5–4 kg | 28 € | 4 | ponoči |
| Morski list | Flounder | Redka | 0,5–3 kg | 35 € | 4 |  |
| Zobatec | Dentex | Epska | 3–12 kg | 26 € | 5 |  |
| Zlata orada | Golden Bream | Legendarna | 2–6 kg | 150 € | 6 | podnevi |
| Slepa ribica | Blind Cavefish | Redka | 0,1–0,5 kg | 270 € | 3 | jama |
| Človeška ribica | Olm | Legendarna | 0,1–0,4 kg | 1900 € | 6 | jama |

### Koralni zaliv / Coral Bay (13)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Klovnica | Clownfish | Navadna | 0,1–0,5 kg | 60 € | 2 |  |
| Papagajka | Parrotfish | Navadna | 1–5 kg | 9 € | 3 |  |
| Morski konjiček | Seahorse | Nenavadna | 0,1–0,4 kg | 150 € | 3 |  |
| Meduza | Jellyfish | Nenavadna | 0,5–4 kg | 16 € | 3 | ponoči |
| Napihovalka | Pufferfish | Nenavadna | 0,5–3 kg | 21 € | 4 |  |
| Skat | Stingray | Redka | 5–25 kg | 9 € | 5 |  |
| Murena | Moray Eel | Redka | 3–12 kg | 17 € | 6 | ponoči |
| Ognjenka | Lionfish | Redka | 0,5–2 kg | 105 € | 5 |  |
| Barakuda | Barracuda | Epska | 5–22 kg | 24 € | 7 |  |
| Mečarica | Swordfish | Legendarna | 40–130 kg | 9 € | 7 |  |
| Koralni zmaj | Coral Dragon | Mitska | 20–60 kg | 75 € | 8 | podnevi |
| Biserni polž | Pearl Snail | Redka | 0,5–3 kg | 140 € | 4 | jama |
| Koralni duh | Coral Phantom | Legendarna | 3–10 kg | 210 € | 7 | jama |

### Ledeno morje / Frozen Sea (12)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Polenovka | Cod | Navadna | 2–10 kg | 9 € | 3 |  |
| Slanik | Herring | Navadna | 0,2–0,8 kg | 80 € | 3 |  |
| Severna kozica | Arctic Shrimp | Navadna | 0,1–0,5 kg | 160 € | 3 |  |
| Losos | Salmon | Nenavadna | 3–14 kg | 14 € | 4 |  |
| Ledeni ligenj | Ice Squid | Nenavadna | 2–9 kg | 21 € | 5 |  |
| Kraljevska rakovica | King Crab | Redka | 2–10 kg | 38 € | 5 |  |
| Morska plošča | Halibut | Redka | 10–60 kg | 8 € | 6 |  |
| Narval | Narwhal | Epska | 200–700 kg | 2,5 € | 7 | podnevi |
| Ledena jegulja | Ice Eel | Legendarna | 8–30 kg | 70 € | 8 | ponoči |
| Beli kit | White Whale | Mitska | 500–1200 kg | 6 € | 9 |  |
| Kristalna postrv | Crystal Trout | Redka | 2–8 kg | 130 € | 5 | jama |
| Ledeni fosil | Frozen Fossil | Legendarna | 20–60 kg | 91 € | 8 | jama |

### Brezno / The Abyss (9)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Svetlejša | Glowfish | Navadna | 0,5–2 kg | 50 € | 4 |  |
| Morska spaka | Anglerfish | Nenavadna | 3–15 kg | 26 € | 5 |  |
| Velikanski ligenj | Giant Squid | Redka | 50–200 kg | 5 € | 7 |  |
| Nautilus | Nautilus | Redka | 1–5 kg | 215 € | 6 |  |
| Morski pes | Shark | Epska | 100–600 kg | 4 € | 8 |  |
| Kladivar | Hammerhead | Epska | 80–400 kg | 5,8 € | 8 |  |
| Prazgodovinka | Ancient Fish | Legendarna | 30–90 kg | 70 € | 8 | ponoči |
| Kraken | Kraken | Mitska | 800–2500 kg | 8 € | 9 | vreme: ⛈️ Nevihta |
| Megalodon | Megalodon | Skrivna | 3000–9000 kg | 12 € | 10 | ponoči |

### Močvirje / The Swamp (13)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Močvirski som | Swamp Catfish | Navadna | 3–20 kg | 27 € | 5 |  |
| Žaba | Frog | Navadna | 0,2–1 kg | 510 € | 4 |  |
| Rak samotar | Hermit Crab | Navadna | 0,3–2 kg | 270 € | 4 |  |
| Piranha | Piranha | Nenavadna | 1–4 kg | 240 € | 6 |  |
| Močvirska želva | Swamp Turtle | Nenavadna | 5–30 kg | 36 € | 5 |  |
| Električna jegulja | Electric Eel | Redka | 4–18 kg | 110 € | 7 | vreme: ⛈️ Nevihta |
| Zelena ščuka | Green Pike | Redka | 5–25 kg | 82 € | 7 |  |
| Strupena napihovalka | Poison Puffer | Redka | 1–6 kg | 360 € | 7 |  |
| Krokodil | Crocodile | Epska | 100–500 kg | 10 € | 8 | ponoči |
| Močvirski duh | Swamp Ghost | Legendarna | 5–20 kg | 670 € | 8 | ponoči |
| Hidra | Hydra | Mitska | 400–1500 kg | 25 € | 9 |  |
| Jamska krastača | Cave Toad | Redka | 0,5–2 kg | 2600 € | 6 | jama |
| Netopirka | Batfish | Legendarna | 2–8 kg | 3900 € | 8 | jama |

### Ognjeno morje / Fire Sea (13)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Pepelnik | Ashfish | Navadna | 1–5 kg | 180 € | 5 |  |
| Žareča skuša | Ember Mackerel | Navadna | 1–6 kg | 160 € | 5 |  |
| Lavna kozica | Lava Shrimp | Navadna | 0,5–3 kg | 315 € | 5 |  |
| Lavni rak | Lava Crab | Nenavadna | 3–15 kg | 120 € | 6 |  |
| Ognjena zvezda | Fire Star | Nenavadna | 1–5 kg | 360 € | 6 |  |
| Bazaltni skat | Basalt Ray | Redka | 20–90 kg | 39 € | 7 |  |
| Obsidianka | Obsidian Fish | Epska | 10–50 kg | 180 € | 8 | ponoči |
| Žareči kladivar | Magma Hammerhead | Epska | 100–500 kg | 18 € | 8 |  |
| Feniksova riba | Phoenix Fish | Legendarna | 8–30 kg | 770 € | 9 | podnevi |
| Lavni zmaj | Magma Dragon | Mitska | 300–1200 kg | 56 € | 9 |  |
| Srce vulkana | Volcano Heart | Skrivna | 50–200 kg | 1300 € | 10 | vreme: ⛈️ Nevihta |
| Magmatni polž | Magma Snail | Redka | 3–12 kg | 960 € | 6 | jama |
| Rubinasti zmaj | Ruby Dragon | Legendarna | 50–200 kg | 340 € | 9 | jama |

### Potopljeno mesto / Sunken City (13)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Marmorna riba | Marble Fish | Navadna | 2–10 kg | 160 € | 6 |  |
| Steklenka | Glassfish | Navadna | 1–4 kg | 370 € | 6 |  |
| Stara amfora | Ancient Amphora | Nenavadna | 5–12 kg | 200 € | 3 |  |
| Bisernica | Pearl Turtle | Nenavadna | 20–80 kg | 37 € | 7 |  |
| Vitez globin | Deep Knight | Redka | 30–120 kg | 49 € | 8 |  |
| Morska luna | Ocean Sunfish | Redka | 200–900 kg | 6,8 € | 7 |  |
| Templjski hobotnik | Temple Octopus | Epska | 60–250 kg | 60 € | 8 |  |
| Zlati nautilus | Golden Nautilus | Epska | 3–12 kg | 1240 € | 8 |  |
| Kraljevi konjiček | Royal Seahorse | Legendarna | 2–8 kg | 5200 € | 9 | podnevi |
| Pozejdonov kit | Poseidon's Whale | Mitska | 2000–8000 kg | 15 € | 10 |  |
| Leviatan | Leviathan | Skrivna | 5000–15.000 kg | 28 € | 10 | ponoči, vreme: ⛈️ Nevihta |
| Mozaična riba | Mosaic Fish | Redka | 5–20 kg | 1100 € | 7 | jama |
| Čuvaj grobnice | Tomb Guardian | Legendarna | 60–250 kg | 510 € | 9 | jama |

### Zvezdno morje / Star Sea (13)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Zvezdica | Little Star | Navadna | 0,5–3 kg | 960 € | 6 |  |
| Mesečeva riba | Moonfish | Navadna | 5–25 kg | 110 € | 6 |  |
| Kometnica | Comet Fish | Nenavadna | 3–12 kg | 430 € | 8 |  |
| Lunin ligenj | Lunar Squid | Nenavadna | 5–20 kg | 258 € | 7 | ponoči |
| Meglična meduza | Nebula Jelly | Redka | 5–20 kg | 520 € | 8 | ponoči |
| Vesoljska želva | Space Turtle | Redka | 50–200 kg | 52 € | 8 |  |
| Nebesni metulj | Sky Lionfish | Redka | 3–12 kg | 870 € | 8 |  |
| Asteroidni rak | Asteroid Crab | Epska | 30–150 kg | 180 € | 9 |  |
| Sončni pes | Sun Shark | Legendarna | 200–900 kg | 83 € | 9 | podnevi |
| Galaktični kit | Galaxy Whale | Mitska | 3000–12.000 kg | 17 € | 10 | ponoči |
| Črna luknja | Black Hole Fish | Skrivna | 10.000–30.000 kg | 25 € | 11 | ponoči |
| Meteoritni ježek | Meteor Urchin | Redka | 2–9 kg | 4400 € | 8 | jama |
| Mračni komet | Dark Comet | Legendarna | 40–160 kg | 1400 € | 9 | jama |

### Podvodni vrtinec / Underwater Whirlpool (11)

| Riba | Angleško | Redkost | Teža | Cena za kg | Težavnost | Kdaj in kje |
|---|---|---|---|---|---|---|
| Mehurčnica | Bubblefish | Navadna | 1–6 kg | 580 € | 6 |  |
| Globinski ježek | Depth Urchin | Navadna | 0,5–3 kg | 1160 € | 6 |  |
| Vrtinčasta jegulja | Spiral Eel | Nenavadna | 5–25 kg | 270 € | 7 |  |
| Biserna meduza | Pearl Jelly | Redka | 4–18 kg | 720 € | 8 |  |
| Kristalni rak | Crystal Crab | Redka | 10–60 kg | 230 € | 8 |  |
| Potopljeni kapitan | Sunken Captain | Epska | 40–200 kg | 170 € | 9 |  |
| Viharni pes | Tempest Shark | Legendarna | 300–1200 kg | 73 € | 10 |  |
| Kristalna luna | Crystal Sunfish | Mitska | 800–3000 kg | 45 € | 10 |  |
| Prvobitna riba | The First Fish | Skrivna | 50–200 kg | 1700 € | 11 |  |
| Svetleči ligenj | Glowing Squid | Redka | 5–20 kg | 1900 € | 8 | jama |
| Duša vrtinca | Soul of the Maelstrom | Legendarna | 30–120 kg | 1900 € | 10 | jama |

## 6. Naloge in dosežki

- **Naloge otočanov:** 89 nalog, opravljaš jih po vrsti pri vsakem otočanu.
- **Pogodbe:** ko otočanu opraviš vse naloge, dobivaš nove brez konca.
- **Dnevne naloge:** 3 na pravi dan. **Tedenske:** 3 na teden, od ponedeljka. Za vse tri dnevne dobiš še 2 čarobna kamna, za vse tri tedenske pa 5.
- **Naročila na tržnici:** 3 na dan v igri, plačajo 2,5-krat več.
- **Kolo sreče:** enkrat na pravi dan.
- **Dopolnjeno morje v knjigi:** denar, 3 čarobni kamni in +10 % sreče za vedno.

Denarne nagrade se ravnajo po vrednosti povprečne ribe tistega morja.

### Ribič Miha / Fisher Mike, Galebji pristan (12)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi ribe · Domača obala | 3 | 130 € · 5 × Črv |
| 2 | Ujemi: Skuša | 3 | 200 € · 5 × Kozica |
| 3 | Izpolni naročila | 1 | 230 € · 5 × Kozica |
| 4 | Popolni ulovi | 3 | 270 € · 🔮 × 1 |
| 5 | Različne ribe v knjigi · Domača obala | 9 | 830 € · 🔮 × 1 |
| 6 | Nalovi kilograme rib · Domača obala | 20 | 330 € · 10 × Kozica |
| 7 | Poslušaj šale otočanov 😂 | 3 | 170 € · 🔮 × 1 |
| 8 | Ujemi ribe, vreme: 🌧️ Dež | 5 | 400 € · 5 × Svetleča vaba |
| 9 | Ujemi: Star škorenj | 1 | 400 € · 🔮 × 1 |
| 10 | Ujemi: Zlata orada | 1 | 990 € · 🔮 × 2 |
| 11 | Odpri skrivna vrata v jami 🚪 | 1 | 460 € · 🔮 × 1 |
| 12 | Ujemi: Človeška ribica | 1 | 990 € · 🔮 × 3 |

### Koralna Kaja / Coral Kaya, Koralija (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Klovnica | 3 | 470 € · 5 × Kozica |
| 2 | Ribe, ujete ponoči · Koralni zaliv | 4 | 660 € · 5 × Svetleča vaba |
| 3 | Skuhaj jedi | 1 | 560 € · 5 × Svetleča vaba |
| 4 | Redkost vsaj: Epska · Koralni zaliv | 1 | 940 € · 🔮 × 1 |
| 5 | Različne ribe v knjigi · Koralni zaliv | 9 | 2100 € · 🔮 × 2 |
| 6 | Zapleši 🕺 · Koralija | 2 | 470 € · 5 × Svetleča vaba |
| 7 | Ujemi: Napihovalka | 2 | 750 € · 5 × Svetleča vaba |
| 8 | 🐟 Jata rib | 2 | 940 € · 🔮 × 1 |
| 9 | Ribe zapored brez pobega · Koralni zaliv | 8 | 1300 € · 🔮 × 1 |
| 10 | Ujemi: Koralni zmaj | 1 | 3800 € · 🔮 × 3 |
| 11 | Ujemi: Biserni polž | 2 | 1300 € · 🔮 × 2 |

### Polarnik Bor / Polar Bo, Mrazovec (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Slanik | 4 | 1600 € · 5 × Svetleča vaba |
| 2 | Ujemi ribo, težjo od 150 kg · Ledeno morje | 1 | 1800 € · 🔮 × 1 |
| 3 | Popolni meti | 5 | 1600 € · 10 × Svetleča vaba |
| 4 | Popolni ulovi · Ledeno morje | 5 | 2300 € · 10 × Velika vaba |
| 5 | Različne ribe v knjigi · Ledeno morje | 9 | 5200 € · 🔮 × 2 |
| 6 | Pobožaj ljubljenčka ❤️ | 5 | 1300 € · 5 × Velika vaba |
| 7 | Ujemi ribe, vreme: 🌫️ Megla | 4 | 2900 € · 🔮 × 1 |
| 8 | Nalovi kilograme rib · Ledeno morje | 1500 | 4200 € · 🔮 × 1 |
| 9 | Ujemi ribe · Brezno | 6 | 7300 € · 🔮 × 2 |
| 10 | Ujemi: Morski psi · Brezno | 2 | 10.000 € · 🔮 × 3 |
| 11 | Ujemi: Kristalna postrv | 2 | 3600 € · 🔮 × 2 |

### Čarovnica Meta / Witch Meg, Meglenica (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Žaba | 4 | 8200 € · 5 × Magnet za zaklade |
| 2 | Ribe, ujete ponoči · Močvirje | 5 | 11.000 € · 🔮 × 1 |
| 3 | Skuhaj jedi | 2 | 9500 € · 🔮 × 1 |
| 4 | Posebne ribe | 3 | 14.000 € · 10 × Zvezdni prah |
| 5 | Različne ribe v knjigi · Močvirje | 9 | 27.000 € · 🔮 × 3 |
| 6 | 👻 Ladja duhov | 1 | 16.000 € · 🔮 × 2 |
| 7 | Začaraj palico 🔮 | 1 | 11.000 € · 🔮 × 1 |
| 8 | Ujemi: Napihovalke | 4 | 15.000 € · 10 × Magnet za zaklade |
| 9 | Ujemi ribe, vreme: ⛈️ Nevihta | 3 | 19.000 € · 🔮 × 2 |
| 10 | Ujemi: Močvirski duh | 1 | 35.000 € · 🔮 × 3 |
| 11 | Ujemi: Netopirka | 1 | 35.000 € · 🔮 × 3 |

### Kovač Vulko / Smith Vulko, Žarogor (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Lavni rak | 3 | 18.000 € · 10 × Velika vaba |
| 2 | Redkost vsaj: Epska · Ognjeno morje | 3 | 27.000 € · 🔮 × 1 |
| 3 | Izpolni naročila | 3 | 27.000 € · 🔮 × 1 |
| 4 | Ujemi ribo, težjo od 300 kg · Ognjeno morje | 1 | 27.000 € · 🔮 × 1 |
| 5 | Različne ribe v knjigi · Ognjeno morje | 10 | 59.000 € · 🔮 × 3 |
| 6 | Nalovi kilograme rib · Ognjeno morje | 1000 | 39.000 € · 🔮 × 1 |
| 7 | Popolni meti | 10 | 30.000 € · 10 × Magnet za zaklade |
| 8 | Ribe zapored brez pobega | 12 | 48.000 € · 🔮 × 2 |
| 9 | Ujemi: Raki | 6 | 39.000 € · 🔮 × 2 |
| 10 | Ujemi: Lavni zmaj | 1 | 95.000 € · 🔮 × 4 |
| 11 | Nakoplji rudo v jamah ⛏️ | 6 | 36.000 € · 🔮 × 2 |

### Arheologinja Ada / Ada the Archaeologist, Stara Atlantida (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Stara amfora | 2 | 33.000 € · 10 × Magnet za zaklade |
| 2 | Najdi zaklade | 3 | 55.000 € · 🔮 × 1 |
| 3 | Izkoplji zaklad z zemljevida | 1 | 66.000 € · 🔮 × 2 |
| 4 | Redkost vsaj: Legendarna · Potopljeno mesto | 1 | 49.000 € · 🔮 × 2 |
| 5 | Različne ribe v knjigi · Potopljeno mesto | 10 | 98.000 € · 🔮 × 3 |
| 6 | Izkoplji zaklade na otokih ⛏️ | 3 | 55.000 € · 🔮 × 1 |
| 7 | Ujemi: Nautilusi in raki samotarji | 3 | 60.000 € · 10 × Magnet za zaklade |
| 8 | 🍾 Steklenica s sporočilom | 2 | 77.000 € · 🔮 × 2 |
| 9 | Ribe, ujete ponoči · Potopljeno mesto | 8 | 77.000 € · 🔮 × 2 |
| 10 | Ujemi: Pozejdonov kit | 1 | 180.000 € · 🔮 × 4 |
| 11 | Odpri skrivna vrata v jami 🚪 | 3 | 88.000 € · 🔮 × 3 |

### Zvezdogled Jaka / Stargazer Jack, Zvezdograd (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi: Zvezdica | 4 | 59.000 € · 5 × Zvezdni prah |
| 2 | Posebne ribe · Zvezdno morje | 4 | 88.000 € · 🔮 × 2 |
| 3 | Izpolni naročila | 4 | 88.000 € · 10 × Zvezdni prah |
| 4 | Redkost vsaj: Legendarna · Zvezdno morje | 2 | 98.000 € · 🔮 × 2 |
| 5 | Različne ribe v knjigi · Zvezdno morje | 9 | 180.000 € · 🔮 × 4 |
| 6 | Ujemi ribe, vreme: 🌠 Zvezdni dež | 4 | 130.000 € · 🔮 × 2 |
| 7 | Ujemi ribe, vreme: 🌈 Mavrica | 4 | 130.000 € · 🔮 × 2 |
| 8 | Popolni ulovi · Zvezdno morje | 10 | 150.000 € · 10 × Zvezdni prah |
| 9 | Ujemi ribo, težjo od 3000 kg · Zvezdno morje | 1 | 230.000 € · 🔮 × 3 |
| 10 | Redkost vsaj: Mitska · Zvezdno morje | 2 | 390.000 € · 🔮 × 5 |
| 11 | Ujemi: Meteoritni ježek | 3 | 160.000 € · 🔮 × 3 |

### Potapljač Žan / Diver Jan, Srce vrtinca (11)

| # | Naloga | Koliko | Nagrada |
|---|---|---|---|
| 1 | Ujemi ribe · Podvodni vrtinec | 5 | 50.000 € · 10 × Magnet za zaklade |
| 2 | Ujemi: Kristalni rak | 2 | 71.000 € · 🔮 × 2 |
| 3 | Najdi zaklade | 4 | 91.000 € · 🔮 × 2 |
| 4 | Popolni ulovi · Podvodni vrtinec | 6 | 91.000 € · 10 × Zvezdni prah |
| 5 | Različne ribe v knjigi · Podvodni vrtinec | 8 | 160.000 € · 🔮 × 5 |
| 6 | 🦈 Velika senca | 2 | 120.000 € · 🔮 × 2 |
| 7 | Nalovi kilograme rib · Podvodni vrtinec | 2500 | 150.000 € · 🔮 × 2 |
| 8 | Ujemi: Potopljeni kapitan | 2 | 180.000 € · 🔮 × 3 |
| 9 | Ribe zapored brez pobega · Podvodni vrtinec | 15 | 240.000 € · 🔮 × 4 |
| 10 | Ujemi: Prvobitna riba | 1 | 610.000 € · 🔮 × 8 |
| 11 | Ujemi: Duša vrtinca | 1 | 300.000 € · 🔮 × 6 |

### Dosežki (37)

| Dosežek | Pogoj | Nagrada |
|---|---|---|
| 🐟 Prvi ulov / First Catch | Ujemi ribo. | 20 € |
| 🎣 Ribič / Angler | Ujemi 50 rib. | 300 € · 🔮 × 1 |
| 🎣 Mojster ribič / Master Angler | Ujemi 250 rib. | 5000 € · 🔮 × 2 |
| 🌊 Legenda morja / Legend of the Sea | Ujemi 1000 rib. | 50.000 € · 🔮 × 5 |
| 📖 Zbiratelj / Collector | 15 različnih rib v knjigi. | 500 € · 🔮 × 1 |
| 📖 Znanstvenik / Scientist | 45 različnih rib v knjigi. | 15.000 € · 🔮 × 3 |
| 📚 Vse ribe sveta / Every Fish in the World | Dopolni celo knjigo rib. | 500.000 € · 🔮 × 10 |
| 🟣 Epsko! / Epic! | Ujemi epsko ribo. | 300 € |
| 🟠 Legendarno! / Legendary! | Ujemi legendarno ribo. | 1500 € · 🔮 × 1 |
| 🔴 Mitsko! / Mythic! | Ujemi mitsko ribo. | 6000 € · 🔮 × 2 |
| 💠 Skrivnost globin / Secret of the Deep | Ujemi skrivno ribo. | 30.000 € · 🔮 × 3 |
| ✨ Brez napake / Flawless | 25 popolnih ulovov. | 2000 € · 🔮 × 1 |
| 🎯 Ostro oko / Sharp Eye | 25 popolnih metov. | 1000 € · 🔮 × 1 |
| 🔥 V ognju / On Fire | Ujemi 10 rib zapored brez pobega. | 800 € · 🔮 × 1 |
| 🔥 Neustavljivo / Unstoppable | Ujemi 40 rib zapored brez pobega. | 20.000 € · 🔮 × 3 |
| 🧬 Čudaki / Oddities | Ujemi 20 posebnih rib. | 3000 € · 🔮 × 2 |
| 🏋️ Tona! / One Ton! | Ujemi ribo, težjo od 1000 kg. | 10.000 € · 🔮 × 1 |
| 🧰 Iskalec zakladov / Treasure Hunter | Najdi 10 zakladov. (Odklene piratski klobuk.) | 5000 € · 🔮 × 1 |
| 🧭 Raziskovalec / Explorer | Obišči vseh 8 otokov. | 25.000 € · 🔮 × 2 |
| 📜 Pomočnik / Helper | Opravi 8 nalog otočanov. | 3000 € · 🔮 × 1 |
| 📜 Junak otokov / Hero of the Islands | Opravi vse naloge otočanov. | 250.000 € · 🔮 × 8 |
| 🔮 Čarovnija / Magic | Začaraj palico. | 1000 € |
| 💰 Trgovec / Merchant | S prodajo zasluži 100.000 €. | 10.000 € · 🔮 × 2 |
| 🍲 Kuhar / Chef | Skuhaj 8 jedi. | 4000 € · 🔮 × 1 |
| 📦 Dostavljavec / Delivery Hero | Izpolni 10 naročil. | 8000 € · 🔮 × 2 |
| 🏴‍☠️ Gusar / Pirate | Izkoplji 3 zaklade z zemljevidov. | 12.000 € · 🔮 × 2 |
| 🐾 Prijatelj živali / Animal Friend | Imej 3 ljubljenčke. | 10.000 € · 🔮 × 1 |
| 👑 Zbirka palic / Rod Collection | Imej vse palice. (Odklene krono.) | 100.000 € · 🔮 × 10 |
| 🤝 Prijatelj otočanov / Friend of the Islanders | Opravi 40 nalog otočanov. | 60.000 € · 🔮 × 4 |
| ✍️ Mojster pogodb / Contract Master | Opravi 10 pogodb. (Dobiš jih, ko otočanu opraviš vse naloge.) | 80.000 € · 🔮 × 4 |
| 📅 Vsak dan nekaj / Something Every Day | Opravi 15 dnevnih nalog. | 15.000 € · 🔮 × 2 |
| 🗓️ Zvest ribič / Loyal Angler | Opravi 6 tedenskih nalog. | 60.000 € · 🔮 × 4 |
| 👻 Lovec na duhove / Ghost Hunter | Trikrat obišči ladjo duhov. | 12.000 € · 🔮 × 2 |
| ⛏️ Krt / The Mole | Izkoplji 15 zakladov na otokih. | 12.000 € · 🔮 × 2 |
| 🕳️ Jamar / Cave Explorer | Obišči vseh 8 jam. | 40.000 € · 🔮 × 3 |
| 🎶 Pevec kristalov / Crystal Singer | Odpri 8 skrivnih vrat v jamah. | 20.000 € · 🔮 × 3 |
| 🐉 Zmajev mladič / Dragon's Baby | Ujemi človeško ribico. | 1000 € · 🔮 × 2 |

## 7. Napredek in oprema

Za stopnjo *n* potrebuješ `50 × n^1,45` XP. Vsaka stopnja da eno točko za talente in +2 % sreče. Vsak talent ima 10 korakov.

| Talent | Na korak |
|---|---|
| 🍀 Sreča / Luck | sreča +5 % |
| 💪 Moč / Strength | palica zmore 10 % težje ribe, napredek +3 % |
| ⏱️ Potrpežljivost / Patience | ribe primejo 3 % hitreje |
| 🎯 Spretnost / Skill | belo polje je malo širše |
| 💰 Trgovanje / Trading | ribe so vredne 2 % več |
| 🧰 Iskanje zakladov / Treasure Hunting | zakladi in čarobni kamni so 8 % pogostejši |

### Oprema

| Oprema | Cena | Učinek |
|---|---|---|
| ⛵ Čoln / Boat | 400 € | plovba do drugih otokov (kupiš ga na pomolu) |
| ⚙️ Motor za čoln / Boat Engine | 5000 € | Čoln pluje 2,5-krat hitreje. |
| 📡 Sonar / Sonar | 2500 € | Pokaže, katere ribe so zdaj v vodi in kako redke so. |
| 🧭 Čarobni kompas / Magic Compass | 20.000 € | Na zemljevidu lahko takoj odpotuješ na otok, kjer si že bil. |
| 🚀 Turbo motor / Turbo Engine | 60.000 € | Čoln pluje še enkrat hitreje. |

### Ljubljenčki

Pomaga vedno en ljubljenček naenkrat.

| Ljubljenček | Cena | Pomoč |
|---|---|---|
| 🐱 Mačka / Cat | 2000 € | ribe so vredne 5 % več |
| 🦜 Papiga / Parrot | 9000 € | ribe primejo 15 % hitreje |
| 🐧 Pingvin / Penguin | 28.000 € | belo polje je širše (nadzor +4) |
| 🦀 Rakec / Little Crab | 60.000 € | dvakrat več zakladov v boju |
| 🐲 Zmajček / Baby Dragon | 150.000 € | hitrost napredka +25 % |
| 🦊 Zvezdna lisica / Star Fox | 300.000 € | dvakrat več posebnih rib in sreča +50 % |

### Kuhanje

Jed deluje 5 minut.

| Jed | Sestavine | Učinek |
|---|---|---|
| 🍲 Ribja juha / Fish Soup | 3 × navadna | sreča +60 % |
| 🍢 Nabodalca z žara / Grilled Skewers | 3 × nenavadna | ribe primejo 40 % hitreje |
| 🍣 Suši / Sushi | 2 × redka | hitrost napredka +35 % |
| 🥘 Morska pojedina / Seafood Feast | 1 × epska + 3 × navadna | nadzor +6, sreča +60 % |
| ✨ Zlata juha / Golden Broth | 1 × legendarna + 2 × nenavadna | 2,5-krat več posebnih rib, sreča +120 % |

### Videz

Izbereš barvo kože, las, majice, hlač in čolna, pričesko in klobuk.

| Klobuk | Kako ga dobiš |
|---|---|
| Slamnik / Straw Hat | 200 € |
| Kapa s šiltom / Cap | 500 € |
| Volnena kapa / Beanie | 1500 € |
| Piratski klobuk / Pirate Hat | Najdi 10 zakladov. |
| Kapitanska kapa / Captain Hat | 12.000 € |
| Čarovniški klobuk / Wizard Hat | 40.000 € |
| Krona / Crown | Imej vse palice. |
| Potapljaška maska / Diving Mask | 90.000 € |

### Akvarij

Ribe v akvariju služijo denar, tudi ko ne igraš (nabere se za največ eno uro). Na začetku so 3 mesta, največ jih je 10. Cene dodatnih mest po vrsti: 2000 €, 6000 €, 15.000 €, 40.000 €, 100.000 €, 200.000 €, 350.000 €.

## 8. Igra v več

Oba načina sta na začetnem zaslonu in pod gumbom 👥 (tipka 4).

### Na enem računalniku

Zaslon se razdeli na dve polovici, oba igrata na isti tipkovnici. Okno mora biti dovolj široko, zato to na telefonu ne gre. Končaš z ✕.

| | Igralec 1 | Igralec 2 |
|---|---|---|
| Hoja | A D | ◀ ▶ |
| Met in boj | preslednica | Enter |
| Pogovor, nakup | E | ▲ |
| Potegni trnek nazaj | R | ▼ |
| Sposobnost palice | F | desni Ctrl |
| Mahanje | Q | desni Shift |

**Kako deluje:** glavna stran odpre igro dvakrat, vsako v svojem okvirju (`iframe`). Tipke razdeli pravemu igralcu in prenaša sporočila med polovicama.

### Po spletu

1. Prvi klikne **Novo povabilo** in kodo pošlje prijatelju.
2. Prijatelj jo prilepi, klikne **Pridruži se** in pošlje svojo kodo nazaj.
3. Prvi prilepi njegovo kodo in klikne **Poveži**.

Igre med tem ne zapirajta. V kodi je naslov tvojega računalnika, zato jo pošlji samo nekomu, ki ga poznaš.

### Preko katerega strežnika gre igra

**Preko nobenega.** Med igro gredo podatki neposredno z enega računalnika na drugega. Zunanji strežnik se uporabi samo za vzpostavljanje povezave po spletu: Googlov STUN, `stun.l.google.com:19302`.

1. Tvoj računalnik vpraša STUN, kakšen je njegov naslov na internetu.
2. Igra ta naslov zapiše v kodo povabila.
3. Kodo prijatelju pošlješ sam, on ti na enak način vrne svojo.
4. Računalnika poznata naslova drug drugega in se povežeta neposredno (WebRTC).

- **Google vidi** samo, da je tvoj internetni naslov vprašal STUN; podatkov iz igre ne dobi.
- **Prijatelj** lahko vidi tvoj internetni naslov.
- **Podatki med igralcema** so šifrirani, za to poskrbi WebRTC.
- **Na enem računalniku** internet ni potreben, ker si polovici zaslona sporočila pošiljata v brskalniku.
- **Slabost:** če omrežje neposredne povezave ne dovoli (na primer šola ali mobilni podatki), se igralca ne moreta povezati. To bi rešil strežnik TURN, ki podatke posreduje, vendar ga igra nima.

### Kaj lahko počneta skupaj

- Vidita drug drugega, mahata, plešeta, si podarjata ribe in pomagata v boju (+20 % črte).
- Tekmi (3 minute): kdo zbere več točk ali kdo ujame najtežjo ribo. Vsi imajo Karbonsko palico, talenti in ljubljenčki ne štejejo.
- Vsak računa svojo igro in 10-krat na sekundo pošlje, kje je in kaj dela.

### Kje je shranjen napredek

| Način | Kam se shrani |
|---|---|
| Sam | `2dfish-1` |
| Po spletu | `2dfish-1` (ista igra) |
| En računalnik, igralec 1 | `2dfish-1` (ista igra) |
| En računalnik, igralec 2 | `2dfish-1-2` (posebna igra) |

- **Po spletu igraš isto igro kot sam.** Denar, ribe, palice in naloge so na tvojem računalniku; kar ujameš s prijateljem, imaš tudi, ko igraš sam.
- **Povezava se ne shrani.** Ko eden zapre igro, je je konec. Naslednjič si pošljeta novi kodi, vsak pa nadaljuje s svojim napredkom.
- **Skupnega sveta ni.** Če prijatelja ni, igraš naprej sam.
- **Igralec 2** ima napredek na računalniku, na katerem je igral. Domov ga prenese s kodo iz nastavitev; koda zamenja igro, ki jo ima doma.

### Čas v igri

Čas v igri je dan ali noč v igri in nima zveze s pravo uro. Od njega je odvisno, katere ribe primejo, ali se pokaže ladja duhov ter kdaj so novi zakopani zakladi, naročila, melodija in ruda v jamah.

Čas, vreme in dogodke na morju določa tisti, ki je povabil (na enem računalniku igralec 1). Če je pri njem noč, se znoči tudi pri tebi. Ko potem igraš sam, se čas nadaljuje od tam, kjer sta končala. Denar, ribe, palice in naloge se zaradi tega ne spremenijo.

Dnevne in tedenske naloge ter kolo sreče gredo po pravem datumu, zato nanje prijateljev čas ne vpliva.

## 9. Slika in zvok

- Svet je narisan v pikslih (3 velikosti), nebo in napisi so gladki.
- Vse slike nariše koda sproti, zunanjih datotek ni.
- Glasba in zvoki nastajajo sproti (WebAudio). Slogi glasbe: samodejno, mirna, vesela, skrivnostna.
- Strašljivi zvoki (Brezno, Močvirje ponoči, ladja duhov) in tresenje zaslona se dajo izklopiti v nastavitvah.

## 10. Tehnična specifikacija

- **Ena datoteka:** `index.html` (HTML, CSS in JavaScript), brez knjižnic. Brez spleta dela vse razen igre po spletu.
- **Risanje:** `canvas` za svet, HTML za okna in gumbe.
- **Shranjevanje:** `localStorage`, ključ `2dfish-1` (drugi igralec `2dfish-1-2`). Igro preneseš na drug računalnik s kodo v nastavitvah.

### Kako deluje

1. **Podatki:** na začetku skripte so tabele (ribe, palice, otoki, naloge). Nova riba je ena vrstica v tabeli.
2. **Stanje:** vse o igralcu je v enem objektu `s`. Ob zagonu ga `ocisti()` pregleda, da pokvarjen zapis ne podre igre.
3. **Zanka:** `zanka()` se ponovi ob vsaki sliki. Najprej `korak()` izračuna premike, potem `narisi()` nariše svet.
4. **Ribolov:** spremenljivka `faza` pove, kaj igralec počne: `stoji → zamah → let → caka → vlek → ulov → stoji`.
5. **Dogodki:** vsako dejanje gre skozi `belezi()`, ki sam preveri, kateri nalogi to šteje.
6. **Slika:** ena plast (`canvas`) za gladko nebo, ena za svet v pikslih in ena za ostre napise.
7. **Zvok:** nastaja sproti, zato ni zvočnih datotek.
8. **Igra v več:** vsak ima svojo igro, drugim pošilja kratka sporočila.

**Primer:** preslednica → `zamah` → trnek poleti → riba prime → `bojKorak()` računa boj → `ujeta()` da ribo v `s.torba`, pokliče `belezi()` in shrani igro.

### Zakaj localStorage in ne IndexedDB

| | localStorage (ima igra) | IndexedDB |
|---|---|---|
| Kaj je | preprost seznam: ključ → besedilo | prava mala baza podatkov |
| Prostor | približno 5 MB | veliko več |
| Primerno za | nastavitve, manjše shranjene igre | slike, zvoke, veliko podatkov |

Shranjena igra je kos besedila (JSON), običajno velik nekaj kilobajtov, slike in zvoki pa nastajajo sproti, zato localStorage zadošča. IndexedDB bi bil smiseln za fotografije ulovov ali veliko shranjenih iger.

**Pozor:** napredek je samo v tem brskalniku. Če izbrišeš podatke brskalnika, izgine. Zato si kodo igre iz nastavitev občasno shrani drugam.

### Zgradba kode

Tabele so na začetku skripte in jih najlažje spreminjaš:

| Tabela | Vsebina |
|---|---|
| `RIBE`, `REDKOSTI`, `MUTACIJE` | ribe, redkosti, posebne ribe |
| `PALICE`, `SPOSOBNOSTI`, `UROKI`, `VABE` | ribiška oprema |
| `OBMOCJA`, `OTOKI`, `JAME`, `VREMENA`, `CUDA` | svet in dogodki |
| `MOJSTRI`, `DOSEZKI`, `TALENTI` | naloge, dosežki, talenti |
| `OPREMA`, `ZIVALI`, `JEDI`, `KLOBUKI`, `KOLO` | nakupi in nagrade |

### Pravila za spreminjanje

1. **Nove ribe, palice in druge vrstice dodaj na konec tabele.** Shranjene igre hranijo zaporedne številke, zato bi se sicer vse zamaknilo.
2. Slovenskega imena ribe ne spreminjaj, ker je z njim zapisana v knjigi.
3. Vsako besedilo potrebuje oba jezika: `L('slovensko', 'english')` ali polji `ime` in `en`.
4. Novo polje v shranjeni igri dodaj v `nova()` **in** v `ocisti()`.
5. Nova palica potrebuje še vrstico v `SPOSOBNOSTI`. Cilj igre (`CILJ`) je vedno zadnja palica v tabeli: če nova palica ne sme postati cilj, ga nastavi na Palico vrtinca (10).
6. Nova vrsta naloge potrebuje `ustreza()`, `opisNaloge()` in klic `belezi()`, za dnevne in tedenske še `VRSTE_DNEVNIH`.

## 11. Preizkusi in znane stvari

**Preizkušeno** v brskalniku Chrome s samodejnimi preizkusi: vseh 89 nalog se da opraviti, stare shranjene igre delujejo, jame, darila in tekme delujejo, zaslon v velikosti telefona je v redu. Robot je naredil več kot 100.000 naključnih potez brez najdene napake.

**Še ni preizkušeno:** pravi telefon, igra po spletu med dvema različnima računalnikoma in zvoki na uho.

**Znano:**

- V igri je še testni trik: 5 hitrih klikov na denar da 1.000.000 €.
- Pri koncu tekme se v preizkusu enkrat ni pokazalo okno z rezultatom. Napake ni bilo mogoče ponoviti.
