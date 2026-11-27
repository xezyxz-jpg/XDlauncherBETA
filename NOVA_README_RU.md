# Nova Launcher — Purple Neon Edition

Это кастомизированная сборка на основе предоставленного архива XMCL.

## Уже интегрировано в исходник
- Фирменная фиолетовая палитра по умолчанию (`xmcl-keystone-ui/src/composables/theme.ts`).
- Геометрический фон пользователя, показывается как branded fallback, когда выбран тип фона `none` (`src/views/AppBackground.vue`).
- Blur + затемнение + фиолетовый ambient overlay.
- Neon-акценты и glass-панели в `src/assets/common.css`.
- Переименование продукта, appId, protocol scheme и артефактов сборки в `Nova Launcher` / `nova`.

## Уже присутствует в исходном XMCL (не написано заново)
- Установка Minecraft и загрузчиков, включая Fabric.
- Microsoft / другие поддерживаемые аккаунты и игровые профили.
- Управление экземплярами, модами и версиями.
- Настройки памяти Java и разрешения.
- Управление скинами и просмотр моделей.
- Диалог Minecraft Friends и функции, поддерживаемые сервисом Minecraft.
- Локализации `ru` и `en`.

## Что пока не добавлено как отдельная функция Nova
- Собственный полноценный стартовый splash с анимацией и брендингом Nova (пока добавлен пользовательский фон интерфейса).
- Новый отдельный 3D-редактор с рисованием пикселей поверх существующего skin UI.
- Собственная серверная система друзей/presence и приглашений. Наличие UI/диалога XMCL не означает, что есть произвольная универсальная социальная сеть.
- Полная переименовка всех строк, идентификаторов, ссылок обновлений, протоколов и метаданных во всех пакетах.

## Сборка
Корневой `package.json` этого архива указывает:
- Node.js `>=22.16.0`
- pnpm `11.10.0`

Из корня репозитория:
```powershell
corepack enable
pnpm install
pnpm dev:main
```
Команда `pnpm dev:main` запускает Electron main process. Для renderer отдельно:
```powershell
pnpm dev:renderer
```
Для сборки:
```powershell
pnpm build
```
См. также оригинальные `README.md`, `CONTRIBUTING.md` и `LICENSE`.

## Важно
Патчи подготовлены на основе присланного архива; в этой среде зависимости Node/pnpm не устанавливались и полноценная Windows-сборка не запускалась. Перед релизом проверь `pnpm install`, `pnpm check`, `pnpm build`, OAuth redirect URIs, updater endpoints, package identifiers и подпись приложения. Сохраняй MIT LICENSE и notices XMCL; Nova не является официальным продуктом Mojang/Microsoft.
