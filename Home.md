Welcome to the stuxia wiki!
# 🦃 Стихія (Stuxia)

**Стихія** — безкоштовний сайт погоди й новин без реклами та без підписок.
Створено з бундючою любов'ю. Працює на відсилках і Доміно 🦃

🌐 **Сайт:** [stuxia.com](https://stuxia.com)

## Що вміє
- 📍 **Погода в кількох точках одразу**: дім, робота, бабуся в селі на одному екрані
- 🎨 **Сильна персоналізація** оформлення та блоків
- 📰 **Новини**: політика лише якщо ви самі її ввімкнете
- 🤖 **ШІ-помічник**: через ваш власний ключ Gemini або офлайн-модель у браузері
- 🗺️ Карти та погодні шари
- 🌍 **26 мов** 
- 🚫 **0 реклами, 0 підписок**

## Де можна користуватися
Сайт, Windows, Linux, Android (APK) та iPhone/iPad (як веб-застосунок).
Детальніше на сторінці [[Встановлення]].

## Символи
Індики **Кейт** і **Доміно** 🦃🦃. Кейт — справжня перша індичка, а Доміно — обличчя Стихії.

## Підтримати
Стихія живе на ентузіазмі та добровільних донатах, вони покривають витрати на сервери.
Окрім Стихії в планах ще кілька приємних речей. Stay tuned!

## Розділи
- [[Встановлення]]
- [[Для розробників]]
- [[Ліцензія]]
# 📥 Встановлення

Найпростіше відкрити [stuxia.com](https://stuxia.com) у браузері. Ставити нічого не треба.

## 🪟 Windows
1. Відкрийте [Releases](https://github.com/TheTurkeyProgramist/stuxia/releases/latest).
2. Завантажте `Stuxia-Setup-Windows.exe` і запустіть.
3. Якщо з'явиться синє вікно **«Windows захистила ваш ПК»**, натисніть
   **«Докладніше» → «Однаково запустити»**. Це нормально для нових програм без
   платного сертифіката підпису: вірусів там немає, код відкритий.

## 🐧 Linux
У [Releases](https://github.com/TheTurkeyProgramist/stuxia/releases/latest) є `.AppImage` (працює всюди) і `.deb` (Ubuntu/Debian).

## 🤖 Android
1. Завантажте `.apk` з [Releases](https://github.com/TheTurkeyProgramist/stuxia/releases/latest).
2. Дозвольте встановлення з невідомих джерел.
> Версія в Google Play готується.

## 🍏 iPhone / iPad
Окремого застосунку з App Store поки немає. Відкрийте stuxia.com у **Safari** →
**Поділитися** → **На початковий екран**. Стихія з'явиться як іконка застосунку.
# 🛠️ Для розробників

## Стек
React 19 + Vite, JSX, Redux Toolkit, i18next, MapLibre, Chart.js, Firebase.
Дані погоди надає [Open-Meteo](https://open-meteo.com). Хостинг на Cloudflare Pages.
Десктоп зібрано на Tauri, Android на Capacitor. Менеджер пакетів — **Bun**.

## Запуск локально
    git clone https://github.com/TheTurkeyProgramist/stuxia.git
    cd stuxia
    bun install
    bun run dev

## Скрипти
| Команда | Що робить |
|---|---|
| `bun run dev` | дев-сервер Vite |
| `bun run build` | продакшн-збірка в `dist/` |
| `bun run preview` | перегляд зібраної версії |
| `bun run lint` | ESLint |
| `bun run test` | тести (`bun test src`) |
| `bun run test:rules` | тести правил Firestore в емуляторі |
| `bun run analyze` | аналіз розміру бандла |
| `bun run dev:cloudflare` | локальна перевірка як на Cloudflare Pages |

## Структура
| Папка | Що там |
|---|---|
| `src/` | код застосунку |
| `public/` | статичні файли |
| `functions/` | Cloudflare Pages Functions |
| `firebase-functions/` | функції Firebase |
| `android/` | проєкт Capacitor для Android |
| `vite-plugins/`, `scripts/` | власні плагіни й допоміжні скрипти |
| `tests/` | тести |

## Деплой і релізи
- **Сайт**: кожен пуш у основну гілку автоматично деплоїться на Cloudflare Pages (`.github/workflows/cloudflare.yml`).
- **Релізи застосунків**: збираються через GitHub Actions, коли додається тег версії, наприклад `v1.1.0` (`tauri-windows-release.yml`).

## Внесок
Знайшли баг або маєте ідею? Відкрийте [Issue](https://github.com/TheTurkeyProgramist/stuxia/issues).
Якщо берете частину коду у свій проєкт, будь ласка, напишіть мені. Деталі на сторінці [[Ліцензія]].