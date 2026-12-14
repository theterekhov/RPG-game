# RPG-game

Учебный проект по JavaScript: пошаговая игра с персонажами, оружием и поединками. Здесь же сдаётся домашнее задание по теме 4.1: проект создан через npm, код написан на современном JavaScript, собирается Babel и проверяется ESLint по стилю Airbnb.

## Что используется

- JavaScript, модули `import`/`export`;
- Node.js 20+ и npm;
- Babel 7 (`@babel/preset-env`, `core-js` 3);
- webpack 5 для сборки и dev-сервера;
- ESLint 8 с `eslint-config-airbnb-base`;
- Jest для тестов.

## Запуск

```bash
npm install
npm start
npm run build
```

## Скрипты

| Скрипт | Что делает |
|---|---|
| `npm start` | запускает dev-сервер с игрой |
| `npm run build` | собирает проект в `dist/` через webpack |
| `npm run build:babel` | транспилирует `src/` в `dist/` через Babel |
| `npm run lint` | проверяет код ESLint |
| `npm test` | запускает Jest |
| `npm run coverage` | считает покрытие тестами |

## Что сделано по теме 4.1

- пакет создан через `npm init`: имя `RPG-game`, версия `1.0.0`, точка входа `index.js`, лицензия ISC, ссылка на репозиторий;
- в `.gitignore` добавлены `node_modules/`, `dist/`, `coverage/` и служебные файлы;
- Babel настроен в `babel.config.json`, используются `@babel/preset-env`, `useBuiltIns: "usage"` и `corejs: 3`;
- сборка запускается скриптами `build` и `build:babel`;
- ESLint настроен в `.eslintrc.json` на `airbnb-base`, папки `dist/` и `coverage/` исключены;
- правило `no-console` отключено, потому что игра печатает ход поединка в консоль.

## Структура

```text
src/
  index.js            точка входа
  css/style.css       стили
  js/                 персонажи, оружие, логика поединка
  __tests__/          тесты Jest
webpack.config.js     сборка
babel.config.json     настройки Babel
.eslintrc.json        правила ESLint
```

## Проверки

```text
npm run lint   без ошибок
npm run build  webpack собрал dist/
npm test       56 тестов в 3 наборах, все прошли
```
