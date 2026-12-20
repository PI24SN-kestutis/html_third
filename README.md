# Trečias PD – „Aukso Barzda“ su Bootstrap

Šiam darbui paėmiau antro PD kirpyklos svetainę ir perdariau išdėstymą su **Bootstrap 5.3.8**. Bootstrap CSS failas įdėtas į `css/vendor/`, todėl veikia ir be interneto. Savo stiliai yra `css/style.css`, jis prijungtas po Bootstrap, kad galėčiau perrašyti spalvas.

Paleidimas: atidaryti `index.html` naršyklėje.

## Kas naudota iš Bootstrap

- tinklelis: `container`, `row`, `col-12`, `col-lg-*`, `col-xl-*`
- meniu: `nav`, `nav-pills`
- galerija: `row-cols-*`, `card`
- kainoraštis: `table`, `table-hover`, `table-responsive`
- forma: `form-control`, `form-select`, `btn`

## Responsive – 4 dydžiai

```html
<aside class="col-12 col-lg-4 col-xl-3">…</aside>
<main class="col-12 col-lg-8 col-xl-9">…</main>
```

| Prietaisas | Plotis | Išdėstymas | Galerija |
| --- | --- | --- | --- |
| Telefonas | iki 575 px | šoninė juosta virš turinio | 1 stulpelis |
| Planšetė | 576–991 px | šoninė juosta virš turinio | 2 stulpeliai |
| Nešiojamas kompiuteris | 992–1199 px | šoninė juosta šalia (4/12) | 3 stulpeliai |
| Didelis ekranas | nuo 1200 px | šoninė juosta šalia (3/12) | 4 stulpeliai |

Galerijai užtenka vienos eilutės:

```html
<div class="row row-cols-1 row-cols-sm-2 row-cols-lg-3 row-cols-xl-4 g-3">
```

`style.css` dar yra `@media` taisyklės tiems patiems pločiams. Jos keičia antraštės dydį ir paraštes, o telefone meniu išdėsto vertikaliai ir mygtukus ištempia per visą plotį.

## CSS3 technikos iš knygos „CSS Secrets“ (Lea Verou)

### Juostuotas fonas

Mėnesio pasiūlymo blokas turi įstrižas juostas, padarytas tik su gradientu, be paveikslėlio:

```css
background: repeating-linear-gradient(45deg, #f6ebdd 0, #f6ebdd 10px, #ecdcc8 10px, #ecdcc8 20px);
```

### Skritulinė diagrama

Pagrindiniame puslapyje diagrama rodo, kiek laiko užima kirpimas (45 min.) ir barzda (30 min.) iš 75 min. komplekso, t. y. 60 % ir 40 %. Apskritimas gaunamas su `border-radius: 50%`, viena pusė nudažoma gradientu, o `::before` pasukamas `rotate(.4turn)` ir taip suformuoja 40 % sektorių. `::before` spalvą paima per `background-color: inherit`.

```css
.duration-pie {
    border-radius: 50%;
    background-color: #a0522d;
    background-image: linear-gradient(to right, transparent 50%, #3f5e5a 0);
}
.duration-pie::before {
    background-color: inherit;
    transform-origin: left;
    transform: rotate(.4turn);
}
```

### Poraštė apačioje (sticky footer)

Kai puslapyje mažai turinio, poraštė vis tiek būna lango apačioje:

```css
body { display: flex; flex-direction: column; min-height: 100vh; }
#layout-container { flex: 1; }
```

## Iš pirmo PD

Liko `!important` pavyzdys: `#layout-container .sidebar-box` nustato pilką spalvą, bet `.sidebar-box { color: #7a3d20 !important; }` ją permuša.

## Pastabos

Trys galerijos nuotraukos imamos iš Unsplash, joms reikia interneto.

## Šaltiniai

- Lea Verou, *CSS Secrets*, O'Reilly, 2015
- [Bootstrap dokumentacija](https://getbootstrap.com/docs/5.3/layout/grid/)
