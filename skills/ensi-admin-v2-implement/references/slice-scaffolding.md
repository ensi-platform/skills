# Создание слайса

Слои, границы и критерии — `../../ensi-admin-v2-architecture/references/placement.md`. Границы импорта проверяет ESLint (навык `ensi-fsd`), отдельной команды границ нет. Генератора слайсов нет: структуру создают вручную. Создавай только то, что есть в принятом плане (пункт «Размещение кода»).

## Шаги

0. **Шаблон.** Кейс есть в таблице [showcase.md](showcase.md) — скопируй шаблон кейса (карточке — вместе с `card-model`), подставь плейсхолдеры и замени демо-поля полями плана. Файлы остаются в тех же папках; структуру шагов 2–6 ниже шаблон уже выдерживает.

1. **Слой.** Выбери по разделу «Правило извлечения» из [placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md). Новый экран — `pages`. Общий блок или общее действие — только если у них уже есть (или одновременно появляются) несколько потребителей; иначе код остаётся в странице. Ресурс API — `entities` вместе с ресурсом, число страниц не считают: раздел «Ресурс API и ключи запросов» в [placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md).
2. **Корень страницы.** `src/pages/<slice>/Page.tsx` — сборка слотов, default export. `index.ts` — именованный реэкспорт (`export { default as PromocodesPage } from './Page'`). Образец — `src/pages/promocodes`, `src/pages/users` и `src/pages/user`. Компонент страницы — `Page.tsx`, блок — `ui/<Name>/index.tsx`.
3. **`entities` и `features`.** `index.ts` — публичный API без `Page.tsx`. Имя слайса — kebab-case (`user`, `promo-code`, `crud-list-page`).
4. **Сегмент.** Слайсу нужен хотя бы один из `ui/`, `model/`, `api/`. Для списка — `model/hooks/use<Entities>List.ts`, образец `src/pages/brands/model/hooks/useBrandsList.ts`.
5. **`ui/`.** Блок для `Page.tsx` — папка `ui/<Name>/index.tsx`. Таб — `ui/<tab>/index.tsx`, секция — `ui/<tab>/components/<Section>/index.tsx`. Файлы папки — раздел «Составной компонент» в `code-style.md`. Папки `ui`, `model`, `api`, `lib`, `config` внутри сегмента не создавай.
6. **`model/`** — только если есть схема, значения формы, сохранение, права или маппинг. Файлы по предмету: `model/<entity>-form/index.ts`, `model/save-<entity>/index.ts`, `model/hooks/use<…>.ts`. Нет логики — нет `model/`.
7. **`api/`** — только в `entities`: запросы и мутации поверх `@shared/api`, объект `<entity>Keys` в `api/keys.ts` ([placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md), «Ресурс API и ключи запросов»). Сегмента `pages/<slice>/api` нет. Вызовы клиента — не из `ui/` и не из страницы.
8. **Публичный API.** `index.ts` реэкспортирует только то, что нужно потребителю. Внутренности наружу не выводи. `export *` не пиши.
9. **Маршрут.** Файл в `src/app/_app/<путь>/` — см. [wiring.md](wiring.md). Пункт меню — только если он в плане.
10. Папки `components/`, `hooks/`, `utils/`, `types/` прямо в слайсе не создавай: `hooks` — внутри `model/`, `components` — `ui/<tab>/components/<Section>/index.tsx` (раздел «Составной компонент» в `code-style.md`).

## Чек-лист архитектуры перед сдачей

- [ ] Слой импортирует только нижестоящие; нет импортов вверх и между слайсами одного слоя.
- [ ] Снаружи слайса импорт идёт через его `index.ts` именованным реэкспортом.
- [ ] Новый слайс `widgets` или `features` имеет несколько потребителей. Слайс `entities` заводят вместе с ресурсом API, даже если страница одна ([placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md), «Ресурс API и ключи запросов»).
- [ ] У страницы сборка в `Page.tsx`, публичный вход в `index.ts`, есть хотя бы один сегмент.
- [ ] Предметная логика лежит в `model/`; `model/` не импортирует `ui/`.
- [ ] Функции клиента вызываются в `entities/*/api`. Из страницы и из `ui/` клиент не вызывают. Страница массив `queryKey` не пишет.
- [ ] Блок `ui` не импортирует внутренние хуки соседнего блока.
- [ ] Виджеты `crud-*`, `table`, `filters` не изменены.
- [ ] Нет папок `components`/`hooks`/`utils`/`types` прямо в слайсе.
- [ ] Маршрут в `src/app/_app` без логики. `src/routeTree.gen.ts` не правился вручную.
