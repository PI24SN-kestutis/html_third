# Trečias praktinis darbas – „Aukso Barzda“ su Bootstrap

Ši svetainės versija sukurta iš antro praktinio darbo. Ji išlaiko kirpyklos turinį ir tamsų aukso spalvos dizainą, bet išdėstymui naudoja CSS karkasą **Bootstrap 5.3.8**. Karkaso CSS failas įdėtas lokaliai į `css/vendor/bootstrap.min.css`, todėl puslapio pagrindinės funkcijos nepriklauso nuo interneto ryšio.

## Paleidimas

Naršyklėje atidarykite `index.html`. JavaScript ir papildomų paketų nereikia.

## Naudotas CSS karkasas

Bootstrap prijungiamas prieš nuosavą stilių failą, kad `css/style.css` galėtų pakeisti karkaso spalvas ir išvaizdą:

```html
<link rel="stylesheet" href="css/vendor/bootstrap.min.css">
<link rel="stylesheet" href="css/style.css">
```

Naudoti Bootstrap komponentai ir klasės:

| Vieta | Bootstrap klasės | Paskirtis |
| --- | --- | --- |
| Pagrindinis išdėstymas | `container`, `row`, `col-12`, `col-lg-*`, `col-xl-*` | Šoninė juosta ir turinys keičia stulpelių plotį pagal ekraną. |
| Navigacija | `nav`, `nav-pills` | Meniu pateikiamas kaip Bootstrap navigacija. |
| Galerija | `row-cols-*`, `g-3`, `card`, `h-100` | Nuotraukos išdėstomos vienodo aukščio kortelėmis. |
| Lentelė | `table`, `table-hover`, `table-responsive` | Kainoraštis turi pažymimą eilutę ir slenka tik savo bloke. |
| Forma | `form-control`, `form-select`, `btn` | Laukai ir mygtukai turi vienodą formą bei tinkamą aukštį. |

`css/vendor/bootstrap-LICENSE.txt` yra Bootstrap MIT licencija. Nuosavas CSS failas tik papildo Bootstrap: nustato prekės ženklo spalvas, paveikslėlių aukštį, skritulinę diagramą ir smulkius telefono vaizdo pakeitimus.

## Responsive design: keturi prietaisų dydžiai

Bootstrap tinklelis yra „mobile first“: bazinės klasės taikomos telefonui, o papildomos klasės įsijungia nuo nurodyto pločio. Pavyzdžiui, pagrindinėje dalyje naudojama:

```html
<aside class="col-12 col-lg-4 col-xl-3">…</aside>
<main class="col-12 col-lg-8 col-xl-9">…</main>
```

| Prietaisas | Plotis | Pagrindinis turinys | Galerija |
| --- | ---: | --- | --- |
| Telefonas | mažiau nei 576 px | `aside` ir `main` vienas po kitu | 1 kortelė eilutėje |
| Planšetė | nuo 576 iki 991 px | `aside` ir `main` vienas po kitu | 2 kortelės eilutėje |
| Nešiojamas kompiuteris | nuo 992 iki 1199 px | 4/12 pločio šoninė juosta ir 8/12 turinys | 3 kortelės eilutėje |
| Didelis ekranas | nuo 1200 px | 3/12 pločio šoninė juosta ir 9/12 turinys | 4 kortelės eilutėje |

Galerijos klasės tai aprašo vienoje eilutėje:

```html
<div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
```

Papildomos `@media` taisyklės faile `css/style.css` pritaiko antraštės, meniu, vidinių paraščių ir nuotraukų dydį tiems patiems keturiems pločių lygiams. Mažesniame nei 576 px ekrane meniu pateikiamas vertikaliai, o formos mygtukai užima visą plotį.

## CSS3 taisyklės iš knygos

Panaudotos trys Lea Verou knygos *CSS Secrets* technikos. Jos turi realią paskirtį svetainėje.

### 1. Juostuotas pasiūlymo fonas

Knygos „Striped backgrounds“ skyriuje aprašoma, kaip keliomis vienodoje vietoje sustojančiomis gradiento spalvomis sukurti juostas be paveikslėlio. Šioje svetainėje ji panaudota mėnesio pasiūlymo bloke:

```css
.sidebar-box {
    background: repeating-linear-gradient(
        45deg,
        #1b1610 0,
        #1b1610 10px,
        #292116 10px,
        #292116 20px
    );
}
```

`repeating-linear-gradient()` kartoja 20 px raštą, o 45° kampas sukuria įstrižas juostas. Fonas išlieka ryškus bet kokio dydžio ekrane ir nereikalauja papildomo vaizdo failo.

### 2. Paslaugų trukmių skritulinė diagrama

Knygos „Simple pie charts“ skyrius parodo, kaip pusapskritimį ir pseudo-elementą galima naudoti procentiniam sektoriui piešti. Pagrindinio puslapio diagramoje lyginama 45 min. kirpimo ir 30 min. barzdos modeliavimo trukmė: 60 % ir 40 % iš 75 min.

```css
.duration-pie {
    border-radius: 50%;
    background-color: #c5a059;
    background-image: linear-gradient(to right, transparent 50%, #617b8c 0);
}

.duration-pie::before {
    background-color: inherit;
    transform-origin: left;
    transform: rotate(.4turn);
}
```

`border-radius: 50%` paverčia kvadratą apskritimu. Gradientas nudažo vieną pusę mėlynai, o `::before` pseudo-elementas su `rotate(.4turn)` suformuoja 40 % sektorių. `background-color: inherit` reiškia, kad pseudo-elementas paveldi auksinę spalvą iš `.duration-pie`; ją pašalinus diagramos vaizdas pasikeistų.

### 3. Poraštė ekrano apačioje

Knygos „Sticky footers“ skyriuje naudojamas lankstusis išdėstymas, kad poraštė trumpame puslapyje būtų apačioje, tačiau ilgesnio turinio neuždengtų:

```css
body {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

#layout-container { flex: 1; }
```

`body` užima bent visą lango aukštį. `#layout-container` gauna likusią laisvą vietą, todėl `footer` nusikelia į apačią be `position: fixed` ir be fiksuoto aukščio skaičiavimo.

## Ankstesnių darbų CSS pavyzdžiai

Išlaikyti pirmame darbe reikalauti pavyzdžiai:

```css
/* ID ir klasės konflikto laimėjimas */
#layout-container .sidebar-box { color: #888; }
.sidebar-box { color: #c5a059 !important; }
```

Be `!important` pasiūlymo tekstas būtų pilkas, nes ID selektorius yra specifiškesnis.

## Patikrinimas

Svetainė patikrinta „Microsoft Edge“ naršyklėje 12 pločių: 320, 375, 575, 576, 768, 991, 992, 1024, 1199, 1200, 1440 ir 1920 px. Kiekviename iš keturių puslapių tikrinta, ar:

- puslapis neturi horizontalaus perpildymo;
- Bootstrap CSS įkeltas iš vietinio failo;
- šoninė juosta ir pagrindinis turinys nuo 992 px išdėstyti greta;
- galerijoje pagal plotį rodomas 1, 2, 3 arba 4 kortelių stulpelis;
- poraštė trumpame puslapyje lieka lango apačioje.

Visos 48 patikros praėjo. Papildomai patikrinta, kad skritulinės diagramos pseudo-elementas iš tiesų paveldi auksinę spalvą ir yra pasuktas 0,4 apsisukimo.

Trys galerijos nuotraukos įkeliamos iš „Unsplash“, todėl jų atsisiuntimui reikia interneto. Pačios svetainės išdėstymas ir Bootstrap CSS veikia lokaliai.

## Šaltiniai

- Lea Verou, *CSS Secrets* (O'Reilly, 2015): „Striped backgrounds“, p. 40–49; „Simple pie charts“, p. 114–117; „Sticky footers“, p. 288–291.
- [Bootstrap 5.3 tinklelio dokumentacija](https://getbootstrap.com/docs/5.3/layout/grid/).
