# Črka po črko v2

**Made by Markec** — samostojna slovenska družabna besedna igra za brskalnik.

## Zagon

Odprite `index.html` ali mapo postrezite s poljubnim statičnim spletnim strežnikom. Projekt ne potrebuje gradnje, strežnika za igro ali zunanjih odvisnosti.

## Načini in potek

- Sam proti računalniku: en človek in eden ali dva računalniška tekmeca.
- Družina na isti napravi: dva, trije ali štirje igralci.
- Dnevna križanka: datum in izbor križanke sta določena po časovnem pasu Europe/Ljubljana.
- Več krogov: ena, tri ali pet križank; po krogu se prikaže lestvica, zmagovalec pa igra finale s petimi izbranimi črkami.
- Finalist se shrani lokalno in se lahko vrne v naslednjo družinsko igro na isti napravi.
- Rezultati, nastavitve in nadaljevanje (tudi med VSE VEM! in finalom) se hranijo samo v lokalni shrambi brskalnika. Igra nima prijav, spletne lestvice ali spletnega večigralstva.

## Vsebina in preverjanje

Vgrajenih je 24 običajnih križank (144 besednih vnosov), 6 finalnih naborov (36 vnosov) ter 200 vsebinskih vprašanj — po 8 za vsako od 25 črk slovenske abecede. Vsako vprašanje z opisom pojma vodi do njegove začetne črke; zbirka vključuje naravoslovje, kraje, kulturo, šport in vsakdanje znanje. Koda ob zagonu preveri število vprašanj, ujemanje odgovora z začetnico, enoličnost vprašanj, opise, križanja in veljavnost finalnih mrež.

## Datoteke

- `index.html` — stran, naslov, opis in metapodatki za deljenje
- `share.svg` — slika za deljenje
- `style.css` — odzivna postavitev in igralni elementi
- `game.js` — vsebina, preverjanje in logika igre
