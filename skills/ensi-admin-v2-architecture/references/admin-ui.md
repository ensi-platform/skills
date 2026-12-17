# admin-ui: что добавить к навыку пакета

Основные правила выбора и подключения примитивов — навык `ensi-admin-ui` (`.agents/skills/ensi-admin-ui`, приходит из пакета `@ensi-platform/admin-ui` через `skills sync`): таблица «задача → примитив», правила формы, импорт субпутём, пути к `Description.md`, `types.ts`, `docs/design-language.md` и токенам. Читай его первым. Нет `node_modules/@ensi-platform/admin-ui` — установи зависимости (`pnpm install`). Здесь — только то, чего в навыке пакета нет, и как пакет подключён в admin-gui-frontend-v2. Сборки страницы — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md).

## Контролы пакета, которых нет в таблице навыка `ensi-admin-ui`

Навык пакета упоминает их только списком «примитивы, которых нет в таблице». Для оценки, цвета, файла и пароля бери эти строки, API — `Description.md` и `types.ts` примитива:

| Данные                    | Контрол          | Субпуть       |
| ------------------------- | ---------------- | ------------- |
| Оценка по шкале           | `FormRating`     | `rating`      |
| Цвет                      | `FormColorField` | `color-field` |
| Файл или картинка с диска | `FormDropzone`   | `dropzone`    |
| Пароль                    | `FormPassword`   | `password`    |

`FormDropzone` в форме сущности: `label` — название поля. Форматы и лимит зона пишет сама из `accept` и `maxSize`, поэтому `accept` задают с расширениями, иначе зона пишет «IMAGE/*». `hint` — только подсказка из данных, если она есть; не повторяй в нём подпись, тип файла или число файлов. Серверному файлу задают `type` по расширению имени (`fileTypeByName` из `@shared/lib`), иначе картинка показывается значком без превью. Рядом с другими полями — `size="sm"` в ячейке сетки. Отдельная секция картинок — `md`. Образец — `src/features/product-attributes/ui/AttributeField/components/AttributeFilesField/index.tsx`.

## Обёртки `@shared/ui` поверх пакета

- `FormTextEditor` — поле с HTML-разметкой страницы. Не путать с `FormTextArea` из `@ensi-platform/admin-ui/textarea` (обычный многострочный текст). Правила подключения — [complex-page.md](../../ensi-admin-v2-implement/references/complex-page.md), раздел «Разметка страницы».
- `Forbidden`, `DocumentTitle`, `Table` без меты и прочие компоненты приложения — [shared-lib.md](shared-lib.md), раздел «ui».

## Правила v2 поверх пакета

- Диалоги и подтверждения страницы (`ActionPopup`, `ConfirmModal`, `DeleteModal` из `action-popup`, свои формы в `Modal`) открываются через `useModal` из `modal-hub`: хук `use<X>Dialog` лежит в `ui/.../hooks`, пропсы — `IModalHubItemProps`. Локальный `useState` с условным рендером в `Page.tsx` не заводят. В диалоге — `Modal` с `pending={pending}` и прямым `onOpenChange` из хаба. Место хука — [placement.md](placement.md).
- Иконка-кнопка: `Button` с `icon={{ Component: Icon }}` и обязательным `aria-label`. Проп `hidden` у `Button` прячет только текст `children`, а не саму кнопку. В виджетах `crud-detail-page` «Назад» и `⋯` сделаны именно так.

## Подключение в приложении (уже сделано)

Токены подключает `src/app/__root.tsx` (`import '@ensi-platform/admin-ui/tokens'`), там же тема и масштаб шрифта: `applyThemeSetting` (`src/shared/lib/theme`) и `applyFontScale` из `@shared/lib` ставят их на `documentElement`. Провайдеры лежат в `src/app/-shell/`: `AdminUiProvider` (подписи `common.aui.*` из `admin-ui-labels.ts`, `Link` через `AuiLink`) — `DocumentBody`, `ModalProvider` — `ModalLayer.tsx`, `ToastProvider`, `ModalHub` и `ToastRegion` — `ToastLayer.tsx`. Страницы это не трогают и второй раз не монтируют. Статус сохранения и удаления показывает каркас через `useToast`.
