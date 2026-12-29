<h1 align="center">Hi, I'm nginx</h1>

<p align="center">
  <a href="https://kekw.fun"><b>kekw.fun</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/opnginx">Telegram @opnginx</a> &nbsp;·&nbsp;
  <a href="#на-русском">На русском</a>
</p>

I design interfaces in Figma and build web apps and small utilities for macOS. My Mac apps live in the menu bar and help with everyday things like scrolling, taking screenshots and controlling music.

## SmoothScroll

<a href="https://github.com/nginx1337/SmoothScroll"><img src="smoothscroll.png" width="100%" alt="SmoothScroll — smooth mouse-wheel scrolling for macOS 27. Swift, about 1,100 lines, no dependencies, no network, 25 tests, MIT."></a>

A tiny menu bar app for macOS 27: every mouse-wheel notch turns into a smooth ease-out glide, synced to your display (60/120 Hz). Trackpads and Magic Mouse are left untouched.

- **Private** — no network, no telemetry, no third-party dependencies
- **Readable** — about 1,100 lines of Swift you can read in one sitting
- **Tunable** — speed, smoothness, acceleration and reverse direction right in the menu
- **Tested** — 25 unit tests for the scrolling core

Source, build steps and settings — [nginx1337/SmoothScroll](https://github.com/nginx1337/SmoothScroll).

## Pegline

<a href="https://github.com/nginx1337/Pegline"><img src="pegline.png" width="100%" alt="Pegline — screenshots on a clothesline under the menu bar, macOS 27. Swift 6, AppKit, Core Animation, FSEvents. About 6,100 lines, no dependencies, no network, 32 tests, MIT."></a>

A menu bar app for macOS 27: every new screenshot hangs on a thin clothesline right under the menu bar, clipped on with a little peg and gently swaying. Click to copy, double-click for Preview, hold for Markup, drag it into any app.

- **Instant** — picks up new screenshots by itself, including ⌃⇧⌘4 clipboard shots and images copied from Telegram
- **Out of the way** — hides on its own; hold the pointer at the top edge or press ⌃⌥⌘L to bring it back
- **Private** — no network, no telemetry, no dependencies; password-manager items on the clipboard are never read
- **Tested** — 32 unit tests plus a built-in self-check that drives the real app

Source, build steps and how it works — [nginx1337/Pegline](https://github.com/nginx1337/Pegline).

## Islet

<a href="https://github.com/nginx1337/Islet"><img src="islet.png" width="100%" alt="Islet — Now Playing as an island at the top of the screen, macOS 27. Swift 6, SwiftUI, Core Animation, Core Audio. About 5,900 lines, no telemetry, 95 tests, 0% idle CPU, MIT."></a>

A menu bar app for macOS 27: whatever is playing shows up as an island at the top of the screen, like Dynamic Island on iPhone. On a MacBook it grows out of the notch, on an external monitor it floats as a pill. Hover and it expands — big artwork, title, seek bar and controls.

- **Any player** — Music, Spotify, browsers, podcasts, VLC, IINA
- **Live** — the equaliser bars follow the Mac's real sound and take their colour from the artwork
- **Out of the way** — hidden when nothing is playing, dims and hides on pause; ⌃⌥⌘N expands and collapses it
- **Light** — about 0% CPU when idle, no telemetry, no dependencies besides the bundled MediaRemote adapter
- **Tested** — 95 unit tests plus a built-in self-check

Source, build steps and how it works — [nginx1337/Islet](https://github.com/nginx1337/Islet).

I also built Axiom, a service for creating personal link pages. Development is on hold.

## Stack

<img src="stack.png" width="100%" alt="Stack: Figma, Nuxt 4, Vue 3, TypeScript, Swift, SQLite, nginx, Linux.">

**Contact** — Telegram [@opnginx](https://t.me/opnginx)

---

## На русском

<details>
<summary><b>Открыть описание на русском</b></summary>

### Про меня

Я nginx. Проектирую интерфейсы в Figma, делаю веб-приложения и небольшие утилиты для macOS. Мои приложения живут в строке меню и помогают с повседневными задачами — от плавной прокрутки до работы со скриншотами и управления музыкой.

### SmoothScroll

Маленькое приложение в строке меню macOS 27: каждый щелчок колёсика мыши превращается в плавный ход с замедлением в такт экрану (60/120 Гц). Трекпад и Magic Mouse не трогаются.

- **Приватно** — без сети, телеметрии и сторонних зависимостей
- **Прозрачно** — около 1100 строк на Swift, можно прочитать целиком
- **Настраивается** — скорость, плавность, ускорение и обратное направление прямо в меню
- **Проверено** — 25 тестов на ядро прокрутки

Код, сборка и настройки — [nginx1337/SmoothScroll](https://github.com/nginx1337/SmoothScroll).

### Pegline

Приложение в строке меню macOS 27: каждый новый скриншот повисает на тонкой верёвке прямо под строкой меню — на маленькой прищепке, чуть покачиваясь. Клик — скопировать, двойной клик — «Просмотр», удержание — «Разметка», перетаскивание — в любую программу.

- **Сразу** — сам находит новые снимки, в том числе сделанные в буфер обмена (⌃⇧⌘4) и картинки, скопированные из Telegram
- **Не мешает** — прячется сам; задержите курсор у верхнего края экрана или нажмите ⌃⌥⌘L, чтобы вернуть
- **Приватно** — без сети, телеметрии и зависимостей; секреты из менеджеров паролей в буфере не читаются
- **Проверено** — 32 теста и встроенная самопроверка, которая управляет настоящим приложением

Код, сборка и устройство — [nginx1337/Pegline](https://github.com/nginx1337/Pegline).

### Islet

Приложение в строке меню macOS 27: то, что сейчас играет, показывается островом у верхнего края экрана — как Dynamic Island на iPhone. На MacBook остров вырастает из чёлки, на внешнем мониторе это отдельная плавающая «таблетка». Наведите курсор, и он раскроется: крупная обложка, название, перемотка и кнопки.

- **Любой плеер** — «Музыка», Spotify, браузеры, подкасты, VLC, IINA
- **Вживую** — полоски эквалайзера показывают настоящий звук Mac и окрашены в цвет обложки
- **Не мешает** — спрятан, когда ничего не играет, на паузе приглушается и прячется; ⌃⌥⌘N раскрывает и сворачивает
- **Легко** — около 0 % процессора в простое, без телеметрии и зависимостей, кроме встроенного адаптера MediaRemote
- **Проверено** — 95 тестов и встроенная самопроверка

Код, сборка и устройство — [nginx1337/Islet](https://github.com/nginx1337/Islet).

Ещё я сделал Axiom — сервис для создания личных страниц со ссылками. Сейчас разработка на паузе.

[kekw.fun](https://kekw.fun) · Telegram [@opnginx](https://t.me/opnginx)

</details>
