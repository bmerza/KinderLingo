# KinderLingo (6 Languages)

![KinderLingo](KinderLingo.jpg)

A collection of interactive educational HTML pages for kids, available in **6 languages**: Romanian, English, German, Chinese, Russian, and Arabic.

**Live demo (GitHub Pages):** [https://bmerza.github.io/KinderLingo/](https://bmerza.github.io/KinderLingo/)

## What's included

- **18 standalone HTML pages** (activities/lessons on topics such as animals, colors, numbers, fruits, weather, etc.).
- **`index.html`** – a main navigation page for browsing all pages in the folder.

## Usage

No server or installation required.

1. Download/clone this folder.
2. Double-click `index.html` (it opens in your browser).
3. Use the **◀ / ▶** arrows or the dropdown menu to navigate between pages. The selected page is displayed below.

It also works on phones and tablets (responsive layout).
> Live version: open the project online at [https://bmerza.github.io/KinderLingo/](https://bmerza.github.io/KinderLingo/).

## Included pages

| File | Romanian | English | German | Chinese | Russian | Arabic |
|---|---|---|---|---|---|---|
| `animale-culori-baloane.html` | Animale, culori, baloane | Animals, colors, balloons | Tiere, Farben, Luftballons | 动物、颜色、气球 | Животные, цвета, шарики | حيوانات، ألوان، بالونات |
| `animale-salbatice-marine-polare.html` | Animale sălbatice, marine, polare | Wild, sea, polar animals | Wilde, Meeres-, Polartiere | 野生、海洋、极地动物 | Дикие, морские, полярные животные | حيوانات برية وبحرية وقطبية |
| `animale-utilaje-recolte.html` | Animale, utilaje, recolte | Animals, machines, harvest | Tiere, Maschinen, Ernte | 动物、机械、收获 | Животные, техника, урожай | حيوانات، آلات، محاصيل |
| `corp-haine-incaltaminte.html` | Corp, haine, încălțăminte | Body, clothes, shoes | Körper, Kleidung, Schuhe | 身体、衣服、鞋子 | Тело, одежда, обувь | جسم، ملابس، أحذية |
| `culori-amestecare-potrivire-curcubeu.html` | Culori, amestecare, potrivire, curcubeu | Colors, mixing, matching, rainbow | Farben, Mischen, Zuordnen, Regenbogen | 颜色、混合、配对、彩虹 | Цвета, смешивание, подбор, радуга | ألوان، خلط، مطابقة، قوس قزح |
| `emotii-expresii-gesturi.html` | Emoții, expresii, gesturi | Emotions, expressions, gestures | Emotionen, Ausdrücke, Gesten | 情绪、表情、手势 | Эмоции, выражения, жесты | مشاعر، تعابير، إيماءات |
| `forme-jucarii-obiecte.html` | Forme, jucării, obiecte | Shapes, toys, objects | Formen, Spielzeug, Gegenstände | 形状、玩具、物品 | Формы, игрушки, предметы | أشكال، ألعاب، أشياء |
| `fructe-flori-copaci.html` | Fructe, flori, copaci | Fruits, flowers, trees | Früchte, Blumen, Bäume | 水果、花朵、树木 | Фрукты, цветы, деревья | فواكه، زهور، أشجار |
| `igiena-dormitor-baie.html` | Igienă, dormitor, baie | Hygiene, bedroom, bathroom | Hygiene, Schlafzimmer, Badezimmer | 卫生、卧室、浴室 | Гигиена, спальня, ванная | نظافة، غرفة نوم، حمام |
| `instrumente-sunete-note.html` | Instrumente, sunete, note | Instruments, sounds, notes | Instrumente, Klänge, Noten | 乐器、声音、音符 | Инструменты, звуки, ноты | آلات، أصوات، نوتات |
| `masini-avioane-trenuri.html` | Mașini, avioane, trenuri | Cars, planes, trains | Autos, Flugzeuge, Züge | 汽车、飞机、火车 | Машины, самолёты, поезда | سيارات، طائرات، قطارات |
| `meserii-unelte-echipamente.html` | Meserii, unelte, echipamente | Jobs, tools, equipment | Berufe, Werkzeuge, Ausrüstung | 职业、工具、设备 | Профессии, инструменты, оборудование | مهن، أدوات، معدات |
| `mingii-actiuni-loc-de-joaca.html` | Mingii, acțiuni, loc de joacă | Balls, actions, playground | Bälle, Aktionen, Spielplatz | 球类、动作、游乐场 | Мячи, действия, площадка | كرات، أفعال، ملعب |
| `numere-legume-rude.html` | Numere, legume, rude | Numbers, vegetables, relatives | Zahlen, Gemüse, Verwandte | 数字、蔬菜、亲属 | Числа, овощи, родственники | أرقام، خضروات، أقارب |
| `semne-cladiri-vehicule.html` | Semne, clădiri, vehicule | Signs, buildings, vehicles | Schilder, Gebäude, Fahrzeuge | 标志、建筑、车辆 | Знаки, здания, транспорт | إشارات، مبانٍ، مركبات |
| `soare-nori-bicicleta.html` | Soare, nori, bicicletă | Sun, clouds, bicycle | Sonne, Wolken, Fahrrad | 太阳、云朵、自行车 | Солнце, облака, велосипед | شمس، غيوم، دراجة |
| `vesela-bauturi-alimente.html` | Veselă, băuturi, alimente | Dishes, drinks, food | Geschirr, Getränke, Lebensmittel | 餐具、饮料、食物 | Посуда, напитки, еда | أطباق، مشروبات، طعام |
| `vremea-insecte-pasari.html` | Vremea, insecte, păsări | Weather, insects, birds | Wetter, Insekten, Vögel | 天气、昆虫、鸟类 | Погода, насекомые, птицы | طقس، حشرات، طيور |

## Adding a new page

1. Add the new `.html` file to the folder (e.g. `new-animals.html`).
2. Open `index.html` and add the file name to the `PAGES` list:

```js
const PAGES = [
  // ...
  "new-animals.html"
];
```

3. Add the labels (translations) to the `LABELS` object in `index.html`:

```js
"new-animals.html": {
  ro: "Animale noi",
  en: "New animals",
  de: "Neue Tiere",
  zh: "新动物",
  ru: "Новые животные",
  ar: "حيوانات جديدة"
}
```

> Note: `index.html` is designed to work when opened directly via double-click (`file://`), so the page list and translations are kept inside `index.html` (they are not auto-discovered from the folder).

## Project structure

```text
.
├── index.html   # Navigator (arrows + multilingual dropdown)
├── README.md
├── LICENSE      # GPL-3.0
└── *.html       # Game/lesson pages
```

## Languages

- Romanian (RO)
- English (EN)
- German (DE)
- Chinese (ZH)
- Russian (RU)
- Arabic (AR)

## License

This project is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details.
