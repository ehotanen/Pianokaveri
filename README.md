# Pianokaveri

Selaimessa toimiva pianonsoiton harjoittelusovellus. Nuotit putoavat koskettimille, ja sovellus tunnistaa soittosi mikrofonista, MIDI-koskettimistosta, kosketusnäytöltä tai tietokoneen näppäimistöltä.

## Käyttö

Valitse valikosta harjoitustapa ja kappale. Nuotit liikkuvat nuottiviivastolla, ja seuraava sävel näkyy myös koskettimistolla.

- **Opettele:** kappale odottaa, kunnes soitat oikean sävelen.
- **Soita tahdissa:** soita nuotti, kun se osuu viivaan. Lopuksi saat 1–3 tähteä.
- **Kuuntele malli:** sovellus soittaa kappaleen, minkä jälkeen on sinun vuorosi.
- **Vapaa soitto:** soita mitä vain, niin kuullut nuotit ilmestyvät viivastolle.

Kappaleet: Ukko Nooa, Maijan karitsa, Tuiki tuiki tähtönen, Jaakko kulta, Kulkuset, Oodi ilolle ja Paljon onnea.

## Pianon kuuntelu

Paina **Kuuntele pianoa** ja salli mikrofoni. Säätöjä ei tarvita: sovellus oppii huoneen taustaäänen ja pianon vireen itse.

Sovellus hyväksyy vain äänen, joka käyttäytyy kuin piano: terävä isku, vakaa sävelkorkeus, vähitellen vaimeneva sointi ja pianolle tyypilliset osasävelet. Puhe, taputukset, koputukset, vihellys ja TV:n ääni jätetään pois.

## Julkaisu GitHub Pagesissa

1. Lataa kaikki tämän kansion tiedostot repositoryn juureen (**Add file → Upload files**).
2. Avaa **Settings → Pages**.
3. Valitse **Deploy from a branch**, haara **main** ja kansio **/ (root)**. Paina **Save**.
4. Muutaman minuutin kuluttua sovellus on osoitteessa `https://KÄYTTÄJÄNIMI.github.io/REPOSITORY/`.

## Kokeilu omalla koneella

```
python3 -m http.server 8000
```

Avaa sitten `http://localhost:8000`. Mikrofoni vaatii https-osoitteen tai localhostin.

## Hyvä tietää

- Mikrofonilla tunnistetaan melodian yksi sävel kerrallaan. Jos soitat vasemmalla kädellä säestystä, tunnistus on epävarmempi.
- Jatkuva puhe soiton aikana voi silloin tällöin tuottaa väärän tunnistuksen.
- Ääni käsitellään laitteessa. Sitä ei tallenneta eikä lähetetä.
- iPadin Safari ei tue MIDI-laitteita.
- Nuottien nimet ovat suomalaisittain: H on valkoinen kosketin ja B sen alennettu sävel.

## Uuden kappaleen lisääminen

Kappaleet ovat `index.html`-tiedoston listassa `SONGS`. Kentät ovat `t` (nimi), `bpm` (tempo), `bar` (iskuja tahdissa), `n` (melodia) ja `c` (soinnut).

Melodia kirjoitetaan muodossa `sävel[oktaavi]:kesto`. Oletuksena oktaavi on 4 ja kesto yksi isku, joten `C` on yhden iskun C4 ja `C5:2` kahden iskun C5. Ylennettyjä säveliä ei voi kirjoittaa. Sävelten pitää olla väliltä C4–E5, jotta ne näkyvät myös puhelimessa. Jos kappaleessa on B-säveliä, lisää `key:'F'`, ja kohotahdin pituus iskuina merkitään kenttään `pick`.

## Fontit

Marcellus, Figtree ja nuottimerkkien Bravura, SIL Open Font License 1.1 (`OFL-Marcellus.txt`, `OFL-Figtree.txt`, `OFL-Bravura.txt`).
