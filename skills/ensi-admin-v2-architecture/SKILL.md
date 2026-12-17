---
name: ensi-admin-v2-architecture
description: Справочник по устройству экранов проекта admin-gui-frontend-v2 (Vite + TanStack, FSD, @ensi-platform/admin-ui). Читай, когда нужно понять, как устроена страница, что умеет каркас crud-*, куда класть код или какой хелпер уже есть. Для вкладок, таблицы на карточке, массовых действий, пикера, дерева и зависимых полей открой ensi-admin-v2-implement/references/complex-page.md. Образец в коде главнее описания. Не планирует и не пишет код — для этого using-skills, writing-plans, grill-me, ensi-admin-v2-implement.
---

# Архитектура (справочник)

Область — проект admin-gui-frontend-v2. Код других проектов (в том числе admin-gui v1 на Next.js Pages Router) сюда не входит и по этим правилам не пишется.

Образцы живого кода. Читай их раньше любого описания. Если описание и код расходятся — правь описание:

| Что                                        | Где                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Список                                     | `src/pages/promocodes/Page.tsx`, `src/pages/users/Page.tsx`                                                                                                                                                                                                                                                   |
| Хук списка                                 | `src/pages/brands/model/hooks/useBrandsList.ts`. Слайс во множественном числе (`brands`), файл в `model/hooks/`                                                                                                                                                                                               |
| Деталка (секции, aside, права, сохранение) | `src/pages/user/` (`Page.tsx`, `index.ts`)                                                                                                                                                                                                                                                                    |
| Деталка без вкладок                        | `src/pages/promocode/`                                                                                                                                                                                                                                                                                        |
| Вкладки карточки                           | `src/pages/product-group/ui/GroupBody/index.tsx`                                                                                                                                                                                                                                                              |
| Операции сущности (запросы, права)         | `src/entities/user/`                                                                                                                                                                                                                                                                                          |
| Каркас списка                              | `src/widgets/crud-list-page/`                                                                                                                                                                                                                                                                                 |
| Каркас деталки                             | `src/widgets/crud-detail-page/ui/index.ts`, слоты — `src/widgets/crud-detail-page/model/slots.ts`, маршрут карточки — `src/widgets/crud-detail-page/model/hooks/useDetailRoute.ts`                                                                                                                            |
| Массовый выбор                             | `src/widgets/table/model/hooks/useBulkSelection.ts`, импорт из `@widgets/table`                                                                                                                                                                                                                               |
| Колонки и фильтры из метаданных            | `src/widgets/table/`, `src/widgets/filters/`, `src/shared/lib/meta/`                                                                                                                                                                                                                                          |
| Файлы маршрутов                            | `src/app/_app/marketing/promocodes/`, карточка каталога — `src/app/_app/products/catalog/$id.tsx`                                                                                                                                                                                                             |
| Переводы                                   | `messages/products/ru.json` и `messages/products/en.json`. Вызов — `m` из `@shared/lib`. Каталог `src/shared/lib/i18n/` генерируется и в git его нет                                                                                                                                                          |
| Слоты и блоки витрины                      | `src/pages/template-records`, `src/pages/template-record` — слоты и блоки; кейсы по одному — `/showcase`, таблица в `../ensi-admin-v2-implement/references/showcase.md`. Мету, права и операции оттуда не копируй: список «Что с витрины не копировать» в `../ensi-admin-v2-implement/references/complex-page.md` |

## Что читать под задачу

| Вопрос                                                                                           | Файл                                                                                                      |
| ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Из чего состоят список и карточка, зачем вкладки, секции, aside, как устроены права и сохранение | [references/page-anatomy.md](references/page-anatomy.md)                                                  |
| Куда класть файл: слои, сегменты, маршрут, алиасы, правило извлечения                            | [references/placement.md](references/placement.md), [placement-screen.md](references/placement-screen.md) |
| Создать новый слайс вручную и проверить архитектуру                                              | `../ensi-admin-v2-implement/references/slice-scaffolding.md`                                                |
| Пропсы, слоты и поведение `CrudListPage` / `CrudDetailPage`, что в виджетах уже есть             | [references/widgets-api.md](references/widgets-api.md)                                                    |
| Готовые хелперы `shared`: `access`, `diff`, `validation`, `meta` и др.                           | [references/shared-lib.md](references/shared-lib.md)                                                      |
| Какой контрол взять, где читать его API                                                          | навык `ensi-admin-ui`; контролы вне его таблицы, обёртки `@shared/ui` и подключение — [references/admin-ui.md](references/admin-ui.md)                                                          |

Читай только нужный файл. Визуальные правила (токены, шрифт, отступы) — навык `ensi-admin-v2-design`. Границы импорта — навык `ensi-fsd`.

## Инварианты

Эти правила не нарушаются без отдельного согласования с человеком. Нарушение записывается в план отдельным пунктом.

1. Список собирается из `CrudListPage` + `useMetaList` + `MetaTable` + `MetaFilters`. Колонки и фильтры приходят из метаданных бэка. Список без метаданных — отклонение.
2. Деталка собирается на `CrudDetailPage`. Своего каркаса страницы нет.
3. Виджеты `crud-*` под одну сущность не расширяют и не копируют. Страница заполняет слоты.
4. Форма одна на карточку, сохранение одно. Вложенность формы не глубже «вкладка → секция → поля».
5. Контролы — только из `@ensi-platform/admin-ui`, импорт только субпутём (`@ensi-platform/admin-ui/button`). Свой Button, Select, Modal, меню не заводят.
6. Права меняют возможность действия, а не силуэт экрана: поле без права правки остаётся на месте.
7. Сгенерированный клиент `src/shared/api/gen` руками не правят. Он перегенерируется `pnpm run open-api:generate`, и только по согласию. Страница берёт операцию из `@shared/api` через `entities`.
