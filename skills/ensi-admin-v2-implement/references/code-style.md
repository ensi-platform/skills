# Стиль кода страницы

Компонент сервиса собирает примитивы `@ensi-platform/admin-ui`. Свой Button, Select, Modal или меню не заводить. Контрол и его API — навык `ensi-admin-ui` и `Description.md` примитива; дополнения v2 и обёртки `@shared/ui` — `../../ensi-admin-v2-architecture/references/admin-ui.md`.

## Каркас компонента

Один компонент на файл. Пропсы — `interface I<Name>Props` над компонентом. Компонент — `const Name: FC<INameProps>`. Хелперы и константы выше компонента. Хуки в начале тела, затем производные значения, затем `return`. Компонент внутри рендера не объявлять. Наружу — `export default`.

Каркас, лимиты, слоты (`local/slot-component-define-slot`, `local/slot-hooks-scope`, `local/meta-list-refetch`, `local/memo-form-props`) и запреты в `pages` — `eslint.config.js`. `slot-hooks-scope` — один файл: слот в AST или `ui/.../components/` (bulk), `ContextMenu.Item` или слот (row menu); линтер не проверяет, что `components/` действительно рендерится внутри слота. `memo-form-props` — литералы в JSX/`return` хука, не `const x = useMemo(...)` выше. Ниже — раскладка и образцы, не дубль правил линта.

```tsx
import { type FC, type ReactNode } from 'react';

import styles from './styles.module.css';

interface IWorkspaceProps {
    children: ReactNode;
    loading: boolean;
}

const Workspace: FC<IWorkspaceProps> = ({ children, loading }) => {
    if (loading) return null;

    return <div className={styles.layout}>{children}</div>;
};

export default Workspace;
```

Дополнительные именованные экспорты (имена полей, типы) — внизу файла: `export default Name; export { personFields }; export type { IRoleOption };`.

Именование: интерфейсы `I…`, типы `T…`, enum `E…`. Имя файла проверяет `local/file-name`: не `utils.ts` / `helpers.ts`. `types.ts` разрешён только рядом с `index.tsx` компонента. Файл компонента клади папкой `<Name>/index.tsx`; папка компонента в `src/pages/*/ui/` с `index.tsx` — PascalCase (`ui/Products/`, `ui/OrderBody/`). Lowercase только у группы без своего `index.tsx` (`ui/primitives/ButtonProduct`, `ui/fields/InputProduct`). Проверяет `local/ui-folder-case` (D-48). `local/file-name` смотрит имя файла (`COMPONENT_FILE` в `eslint/plugin.js`). Исключения, которые `local/file-name` уже пропускает: `Page.tsx`, `index.tsx`, маршруты `src/app/_app/**`. Куда класть файл экрана — [placement-screen.md](../../ensi-admin-v2-architecture/references/placement-screen.md): слайс страницы и файлы `model/` в kebab-case. Файл без JSX называй `.ts` (`local/no-jsx-extension-without-jsx`), хук — `useX.ts` (`local/hook-file-name`).

## Сравнение

Сравнение — только `===` / `!==` (`eqeqeq` в eslint).

## Составной компонент

Раскладка одна для `pages`, `widgets` и `shared/ui`. Вкладка страницы — тот же составной компонент. Образец панели-компонента — `src/pages/user/ui/Profile`.

Вложенный компонент клади папкой `components/<Child>/` с `index.tsx` и `styles.module.css`. Папку назови именем этого компонента: родитель в пути — `<Component>`, вложенный — `<Child>`. Глубже — та же папка. Корневые типы компонента клади в `types.ts` рядом с `index.tsx`, не в `utils/`. `local/file-name` пускает `types.ts` только в этой папке. Хук компонента клади в `hooks/useX.ts`, предметный файл — в `utils/<предмет>.ts`. Имя `utils.ts` не используй: его запрещает `local/file-name` (раздел «Каркас компонента»).

```
ui/<Component>/
  index.tsx
  styles.module.css
  types.ts
  hooks/useX.ts
  utils/<предмет>.ts
  components/<Child>/
```

`model/` в это дерево не входит: она сосед сегмента `ui/` в слайсе. Хук и расчёт, общие для нескольких блоков `ui`, клади в `model/` слайса.

- Хук экспортируй из `hooks/useX.ts` компонента или из `model/` слайса. `local/hook-file-name` пропускает `useX.ts` в пути с `/ui/` без `/components/`. Из `components/**` хук не экспортируй: путь содержит `/ui/` и `/components/`.
- `local/tab-folder` ограничивает только файлы прямо в каталоге вкладки (`index.tsx` и `styles.module.css`). Подпапки `hooks/` и `utils/` он не запрещает. Область правила — `../../ensi-admin-v2-architecture/references/placement.md`.
- Папку, которая импортирует `./styles.module.css`, оставь с одним `.tsx` (`local/own-styles-folder`).

## Колонки таблицы

Колонки таблицы и другие чистые значения с `m()` описывает функция над компонентом. Вызови её в теле: `const columns = attributeColumns()`. В `useMemo` её не оборачивай. Образец — `columns()` в `src/pages/catalog-product/ui/Groups/index.tsx`. Ячейку с разметкой вынеси в отдельный компонент: в файле JSX возвращает одна функция (`local/one-jsx-function-per-file`).

`local/message-on-render` в `src/pages/**/ui` ловит `useMemo` с литералом `[]`, если фабрика или локальная функция того же файла вызывает `m()`. Сообщение правила: вызови функцию в теле. Вызов через `React.useMemo` и функции из других файлов правило не видит. Каталог вкладки — `local/tab-folder`, правило в `../../ensi-admin-v2-architecture/references/placement.md`.

## Стили

- Файл `styles.module.css` рядом с компонентом, импорт только `./styles.module.css` (`no-restricted-imports`). В папке с этим импортом один компонент: общий css на несколько `tsx` ловит `local/own-styles-folder`. Классы в camelCase (`selector-class-pattern`). `font-*`, `line-height`, hex и px на `margin` / `padding` / `gap` / `border-radius` (кроме `1px` и `2px`) проверяет stylelint (`pnpm run lint:css`).
- Отступы, цвета, радиусы — `var(--aui-*)`. Сырые px/hex только если токена нет.
- Текст — `typographyStyles` из `@ensi-platform/admin-ui/typography`. Иконки — `@ensi-platform/admin-ui/icons`.
- Несколько классов — `cn` из `classnames`.
- Раскладка — `GridLayout` и `FlexLayout` из `@ensi-platform/admin-ui/grid-layout` и `@ensi-platform/admin-ui/flex-layout`. Узкая вёрстка страницы — в своём `styles.module.css`.
- Заголовок раздела в теле карточки — `CrudDetailPage.Title`, подпись группы полей внутри раздела — `CrudDetailPage.Title level="group"`. Группа полей — `CrudDetailPage.Group title`; линия между соседними блоками в `FlexLayout` / `GridLayout` — `CrudDetailPage.Body.Divider`. Свой `<section aria-label>` с дублем подписи, свой `h2`/`h3` с классом `.title` и своя линия между блоками не заводи. Заголовок страницы и карточки рисует `Header` каркаса.
- `CrudDetailPage.SectionMenu` ставь без `div`-обёртки на всю высоту: его корень сам заполняет высоту родителя. Промежуточная обёртка нужна, только если рядом с `SectionMenu` есть другой блок (предупреждение, поле) — тогда она держит оба блока.

```tsx
import { typographyStyles } from '@ensi-platform/admin-ui/typography';
import cn from 'classnames';

<span className={cn(typographyStyles.bodyS, styles.userName)}>{name}</span>;
```

```css
.layout {
    display: flex;
    min-height: 100vh;
}
```

Правила визуала (токены, шрифт, отступы) — навык `ensi-admin-v2-design`.

## Импорты

Импорт примитива — только субпутём:

```tsx
// Плохо
<button className={styles.submit} type="submit">
    Сохранить
</button>;

// Хорошо
import { Button } from '@ensi-platform/admin-ui/button';

<Button type="submit">Сохранить</Button>;
```

Порядок импортов задаёт `importOrder` в `createFsdEslintConfig` (`eslint.config.js`): внешние пакеты, затем `@app`, `@pages`, `@widgets`, `@features`, `@entities`, `@shared`, затем относительные. Между группами пустая строка. Формат проверяет `./node_modules/.bin/prettier --check` по изменённым файлам — команда сдачи в навыке `ensi-admin-v2-implement`.

## Форматирование (prettier и eslint)

- Отступ 4 пробела, одинарные кавычки, ширина 120, `trailingComma: 'es5'`, `arrowParens: 'avoid'`.
- Пустую строку перед `return` ставь как в `src/pages/user/Page.tsx`. Правило `padding-line-between-statements` в конфиге выключено, на него не опирайся.
- Вложенный тернарник заменяй ранним `return` или переменной.
- `react/no-array-index-key` — не используй индекс как `key` без причины.

## Лимиты eslint

Лимиты заданы в `eslint.config.js` (блок `rules` над `createFsdEslintConfig`) и падают ошибкой, не предупреждением:

| Правило                   | Лимит                                       |
| ------------------------- | ------------------------------------------- |
| `max-statements`          | 10 операторов в функции                     |
| `max-lines-per-function`  | 50 строк без пустых и комментариев          |
| `max-params`              | 3 параметра — больше передавай объектом     |
| `max-lines`               | 300 строк в файле без пустых и комментариев |
| `complexity`              | 20                                          |
| `max-depth`               | 4 уровня вложенности блоков                 |
| `max-nested-callbacks`    | 10                                          |
| `max-statements-per-line` | 1                                           |
| `react/jsx-max-depth`     | 3 уровня JSX                                |

Упёрся в лимит — выноси хелпер, хук или компонент слота через `defineSlot` ([widgets-api.md](../../ensi-admin-v2-architecture/references/widgets-api.md), раздел про слоты). `eslint-disable` для этих правил не ставь.

- `no-console` разрешает только `warn`, `error`, `info`.
- Предпочитай `type`-импорты для типов: `import { type FC } from 'react';`.
