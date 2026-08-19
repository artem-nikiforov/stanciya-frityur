# Графика тренажёра: что нарисовано и что можно догенерировать

Графика тренажёра двух видов.

**1. Сгенерированная иллюстрация.** Главная сцена станции на стартовом экране —
растровая картинка, сделанная по промту «station» (он ниже и продублирован
комментарием в `index.html` рядом со слотом). За ней в разметке оставлена
резервная заглушка ДС: если файл удалить или переименовать, вместо пустого
места покажется она.

| Слот | Файл | Промт |
|---|---|---|
| Стартовый экран, «Станция фритюр» | `assets/station.webp` (1600×1000) | **station** (ниже) |

**2. Всё остальное — инлайн-SVG внутри `index.html`**: собрано на токенах
дизайн-системы, масштабируется без потерь, весит ноль лишних килобайт,
работает офлайн и перекрашивается вместе с подразделом и темой.

Ниже — промт для слота и промты на случай, если методист захочет заменить
вектор на фотографию или 3D-рендер. Промты писать в ИИ-генератор как есть (они
на английском — так модели точнее держат стиль). Общее требование ко всем
кадрам: никакого читаемого брендинга, никаких лиц крупным планом, чистый
тёплый фон.

---

## Обложка: `assets/hero.svg`

Обложка (векторная, нарисована вручную). Дизайн-система сама ищет картинку
обложки по очереди: `hero.webp → hero.png → hero.jpg → hero.jpeg → hero.svg`.

**Значит: положишь `hero.png` рядом — он автоматически перекроет `hero.svg`,
править разметку не нужно.** Пропорции — примерно квадрат, прозрачный или
светлый фон, объект по центру.

> **Промт «hero»**
> Product photo of a stainless steel deep-fryer basket filled with golden
> chicken nuggets and french fries, lifted just above a fryer vat with hot oil,
> light steam, one blue-handled and one red-handled pair of kitchen tongs
> resting beside it, soft warm studio light, clean cream-white background
> (#F9F2E7), subtle shadow, photorealistic, 3/4 angle, square composition,
> no text, no logos, no people.

---

## Слот `assets/station.webp` — промт «station»

Это **главный кадр тренажёра**: по нему ученик знакомится с оборудованием, о
котором дальше идут все задания. Картинка уже сгенерирована и лежит в
`assets/station.webp`; промт сохранён здесь и комментарием в `index.html`,
чтобы кадр можно было перегенерировать или заменить фотографией, не выясняя
требования заново.

> **Промт «station»**
> Wide interior photograph of a fast-food restaurant fry station, shot straight
> on from the customer side of the counter, eye level, 35mm lens, everything in
> focus. Center of frame: a stainless steel double deep fryer with two separate
> open oil vats side by side — the left vat holds a wire basket with golden
> breaded nuggets, the right vat holds a wire basket with french fries. Light
> steam rises from both vats. Above the vats, a control panel with a small
> digital display and round cooking-mode buttons, one of them lit green. On a
> rail above the fryer hang two pairs of kitchen tongs: one with bright blue
> handles, one with bright red handles, clearly separated and clearly different
> in colour. To the right of the fryer, a stainless steel holding cabinet (PHU)
> with two shelves, a pan of cooked product on the upper shelf and a small
> green timer display showing time remaining. On the counter in front of the
> PHU stands a shallow transport pan. Clean, well-lit professional kitchen,
> warm neutral daylight mixed with the warm glow of the holding cabinet,
> cream-white walls, spotless stainless steel. Photorealistic, sharp,
> commercial food-service photography.

**Обязательно в кадре** (без этого экран теряет смысл):

1. **две раздельные жарочные ванны** — закуски и картофель нельзя путать, это
   прямая ошибка из задания 2;
2. **щипцы двух цветов**, синие и красные, различимые с первого взгляда —
   главное правило всего тренажёра;
3. корзины фритюрницы;
4. панель выбора режима;
5. **шкаф PHU с видимым таймером** — о нём ситуация 4 задания 3;
6. транспортировочный пэн на столе.

**Не должно быть в кадре:** людей и лиц, читаемых логотипов и вывесок, любого
текста и надписей, грязи и подгоревшего масла, тёмной «атмосферной» засветки,
эффекта «рыбий глаз», размытого фона.

**Формат:** 16:10 горизонтально (слот уже задан таким), от 1600 px по ширине,
`.webp` или `.png`.

**Как заменить:** положить новый файл под тем же именем `assets/station.webp`
— разметку править не нужно. Другое имя или формат — поменять `src` у `<img>`
внутри `.ku-img` на стартовом экране.

---

## Сцены внутри `index.html` (инлайн-SVG)

Каждая сцена помечена в коде комментарием «AI-ART» с названием промта. Чтобы
заменить сцену фотографией, подставь вместо блока `<div class="fr-scene">…</div>`
разметку ДС:

```html
<div class="ku-img">
  <img src="assets/имя-файла.webp" alt="Описание сцены">
</div>
```

| Где | Что нарисовано | Промт |
|---|---|---|
| Задание 3 · ситуация 1 | Замороженные луковые кольца берут **красными** щипцами | **tongs** |
| Задание 3 · ситуация 2 | Аллергенный продукт готовят обычными щипцами в обычной корзине, без маркировки | **allergen** |
| Задание 3 · ситуация 3 | Подгоревшие наггетсы переложены в пэн для списания | **waste** |
| Задание 3 · ситуация 4 | Готовый продукт стоит в PHU, кнопка таймера не нажата | **phu** |

> **Промт «tongs»**
> Close-up of a gloved hand using red-handled kitchen tongs to pick up frozen
> onion rings from an open frozen food bag, frost on the product, stainless
> steel counter, cool neutral lighting, photorealistic, no faces, no branding.

> **Промт «allergen»**
> Close-up of a fast-food kitchen counter: a food package marked with an
> allergen symbol, a standard unmarked fryer basket and standard tongs next to
> it, no colour-coded allergen labelling anywhere, neutral lighting,
> photorealistic, no people, no readable branding.

> **Промт «waste»**
> Close-up of burnt, dark-brown chicken nuggets placed in a red waste pan
> labelled for disposal on a stainless steel kitchen counter, neutral lighting,
> photorealistic, no people, no readable branding.

> **Промт «phu»**
> Close-up of a fast-food holding cabinet (PHU) with a pan of cooked nuggets
> inside and the timer button clearly not pressed, timer display blank, warm
> lighting from the cabinet, photorealistic, no people, no readable branding.

---

## Пиктограммы (спрайты в начале `index.html`)

- **Lucide** (`ku-design-system/icons`, лицензия ISC) — интерфейсные иконки,
  красятся `currentColor`. Нужна новая — возьми файл из `icons/` ДС и добавь
  `<symbol>` в спрайт.
- **Предметные пиктограммы станции** (`#i-fryer`, `#i-timer`, `#i-allergen`) —
  дорисованы в стиле Lucide: viewBox 24, обводка 2, круглые концы.
- **Иллюстрации оборудования и продуктов** (`#g-*`) — заливки на токенах
  палитры:

  | Символ | Что это |
  |---|---|
  | `g-tongs-blue` / `g-tongs-red` / `g-tongs-allergen` | щипцы: замороженное / готовое / аллергенное |
  | `g-basket` / `g-basket-fries` / `g-basket-full` | обычная корзина / корзина только для картофеля / перегруженная |
  | `g-nuggets`, `g-onion`, `g-burnt` | наггетсы, луковые кольца, подгоревший продукт |
  | `g-pan`, `g-pan-transport`, `g-waste-pan` | пэн, транспортировочный пэн, пэн для списания |
  | `g-phu` / `g-phu-off` | PHU с включённым и с невключённым таймером |
  | `g-dispenser`, `g-bin`, `g-panel`, `g-vat-snack` | дозатор, картофельный бин, панель режимов, ванна для закусок |
  | `g-shake`, `g-shake-in`, `g-drain` | встряхнуть вынутую корзину, встряхнуть внутри ванны (ошибка), дать маслу стечь |
  | `g-frozen-pack`, `g-allergen-pack` | замороженная упаковка, упаковка со знаком аллергена |

Правило ДС: эмодзи вместо иконок не используем, сырые цвета в разметку не
пишем — только токены `--ku-*` / `--fr-*`. Исключение — `assets/hero.svg`: он
подключается как `<img>`, где переменные страницы недоступны, поэтому цвета в
нём вшиты значениями из палитры.
