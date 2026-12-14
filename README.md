# RPG-game

Пошаговая RPG-игра на чистом JavaScript: персонажи, оружие и поединки. Проект собран по всем требованиям «Рабочего окружения современного проекта»: пакет создан через `npm`, код написан на ES6+, транспилируется Babel и проверяется ESLint по стилю Airbnb.

## Стек

- JavaScript (ES2022, модули `import`/`export`);
- npm 12, Node.js 20+;
- Babel 7 (`@babel/preset-env`, `core-js` 3);
- webpack 5 (сборка и dev-сервер);
- ESLint 8 + `eslint-config-airbnb-base`;
- Jest 30 (56 тестов).

## Установка и запуск

```bash
npm install
npm start        # dev-сервер с игрой
npm run build    # production-сборка в dist/
```

## Скрипты

| Скрипт | Что делает |
|---|---|
| `npm start` | webpack dev server, разработка |
| `npm run build` | production-сборка в `dist/` |
| `npm run build:babel` | транспиляция `src/` в `dist/` силами Babel |
| `npm run lint` | проверка кода ESLint |
| `npm test` | прогон Jest, 56 тестов |
| `npm run coverage` | покрытие тестами |

## Рабочее окружение (тема 4.1)

- `package.json` создан через `npm init`: имя `RPG-game`, версия `1.0.0`, entry point `index.js`, лицензия ISC, ссылка на репозиторий;
- `.gitignore` исключает `node_modules/`, `dist/`, `coverage/` и служебные файлы;
- Babel настроен в `babel.config.json`: `@babel/preset-env` с `useBuiltIns: "usage"` и `corejs: 3`, полифилы подключаются только для используемых возможностей;
- сборка запускается скриптом `build` (webpack) и `build:babel` (`babel src -d dist`);
- ESLint настроен в `.eslintrc.json` на `airbnb-base`, `dist/` и `coverage/` исключены через `.eslintignore` и `ignorePatterns`; правило `no-console` отключено, потому что игра выводит ход поединка в консоль.

## Структура

```text
src/
  index.js            точка входа
  css/style.css       стили
  js/                 персонажи, оружие, логика поединка
  __tests__/          тесты Jest
webpack.config.js     сборка
babel.config.json     транспиляция
.eslintrc.json        правила стиля
```

## Проверки

```text
npm run lint   — без ошибок
npm run build  — webpack собрал dist/
npm test       — 56 тестов, 3 набора, все прошли
```
