# Занятие 10. Автоматические тесты Express API и SQLite

## О занятии
В ЛР5–8 мы создали Express API, SQLite и браузерный интерфейс с поиском и пагинацией. В ЛР9 научились выполнять несколько SQL-изменений в транзакции. Теперь научимся **проверять программу автоматически**, а не только через ручные запросы и скриншоты.

Используем встроенные модули современных Node.js: node:test и node:assert/strict, а для HTTP — встроенный fetch(). Отдельные фреймворки не требуются.

## 1. Что такое тест
Тест подготавливает условия, выполняет действие и сравнивает фактический результат с ожидаемым.

~~~javascript
const test = require('node:test');
const assert = require('node:assert/strict');

test('сумма чисел', () => {
  assert.equal(2 + 3, 5);
});
~~~

Запуск: node --test. Ошибка в assert означает, что поведение не совпало с ожиданием.

## 2. Какие тесты нужны
- Модульные: отдельная функция, например валидация.
- Интеграционные: настоящий Express-маршрут + SQLite.
- Сценарные API: последовательность POST → GET → PATCH → DELETE.

В этой работе обязательно проверяем **реальные HTTP-ответы** и **состояние отдельной тестовой базы**.

## 3. Изолированная база
Нельзя запускать тесты на рабочей data.db. Используйте :memory: или отдельный временный файл:

~~~javascript
const Database = require('better-sqlite3');

function createDb() {
  const db = new Database(':memory:');
  db.pragma('foreign_keys = ON');
  db.exec(`
    CREATE TABLE inventories (
      id INTEGER PRIMARY KEY,
      name TEXT NOT NULL UNIQUE,
      quantity INTEGER NOT NULL CHECK(quantity >= 0)
    );
    CREATE TABLE transfers (
      id INTEGER PRIMARY KEY,
      from_id INTEGER NOT NULL REFERENCES inventories(id),
      to_id INTEGER NOT NULL REFERENCES inventories(id),
      quantity INTEGER NOT NULL CHECK(quantity > 0),
      CHECK(from_id <> to_id)
    );
  `);
  return db;
}
~~~

Используйте схему своей ЛР9. Каждый тест должен получать собственные исходные данные.

## 4. Отделение приложения от запуска сервера
Плохо: app.listen(3000) выполняется сразу при импорте файла тестом.

Лучше создать фабрику приложения:

~~~javascript
// app.js (CommonJS)
const express = require('express');
function createApp(db) {
  const app = express();
  app.use(express.json());
  // здесь маршруты, использующие db
  return app;
}
module.exports = { createApp };
~~~

~~~javascript
// server.js
const { createApp } = require('./app');
const Database = require('better-sqlite3');
const db = new Database('data.db');
// инициализация базы
createApp(db).listen(3000);
~~~

Это архитектурный пример. Внутрь createApp() перенесите свои реальные маршруты.

## 5. Проверка отдельной функции
~~~javascript
function isPositiveInteger(value) {
  return Number.isSafeInteger(value) && value > 0;
}
module.exports = { isPositiveInteger };
~~~

~~~javascript
const test = require('node:test');
const assert = require('node:assert/strict');
const { isPositiveInteger } = require('../validation');

test('валидные и невалидные значения', () => {
  assert.equal(isPositiveInteger(3), true);
  assert.equal(isPositiveInteger(0), false);
  assert.equal(isPositiveInteger(-3), false);
  assert.equal(isPositiveInteger('3'), false);
  assert.equal(isPositiveInteger(1.5), false);
});
~~~

Важно проверять и успешные случаи, и граничные или ошибочные.

## 6. HTTP-интеграционный тест
~~~javascript
const test = require('node:test');
const assert = require('node:assert/strict');
const { once } = require('node:events');
const { createApp } = require('../app');
const { createDb } = require('../db-test');

test('нулевое количество даёт HTTP 400', async t => {
  const db = createDb();
  const server = createApp(db).listen(0);
  await once(server, 'listening');

  t.after(async () => {
    await new Promise((resolve,reject) =>
      server.close(err => err ? reject(err) : resolve()));
    db.close();
  });

  const base = 'http://127.0.0.1:' + server.address().port;
  const response = await fetch(base + '/api/transfers', {
    method: 'POST',
    headers: {'Content-Type':'application/json'},
    body: JSON.stringify({fromId:1,toId:2,quantity:0})
  });

  assert.equal(response.status, 400);
  const result = await response.json();
  assert.ok(result.error);
});
~~~

Здесь db-test.js — ваш собственный модуль с функцией createDb(), показанной выше. listen(0) выбирает свободный порт, once() ждёт готовности, t.after() закрывает соединения.

## 7. Arrange → Act → Assert
~~~text
Arrange: склад A=10, B=5.
Act:     POST /api/transfers с quantity=3.
Assert:  HTTP 201, A=7, B=8, история +1.
~~~

Ошибка:
~~~text
Arrange: склад A=10, B=5.
Act:     запрос quantity=99.
Assert:  HTTP 409, A=10, B=5, журнал не изменился.
~~~

**Недостаточно проверить только статус 201:** нужно прочитать фактические данные из SQLite.

## 8. Автоматическая проверка rollback
~~~javascript
const test = require('node:test');
const assert = require('node:assert/strict');

test('ошибка откатывает изменение', () => {
  const db = createDb();
  try {
    db.prepare("INSERT INTO inventories (id,name,quantity) VALUES (1,'A',10)").run();

    const tx = db.transaction(() => {
      db.prepare('UPDATE inventories SET quantity=7 WHERE id=1').run();
      throw new Error('test failure');
    });

    assert.throws(() => tx(), /test failure/);
    const row = db.prepare('SELECT quantity FROM inventories WHERE id=1').get();
    assert.equal(row.quantity, 10);
  } finally {
    db.close();
  }
});
~~~

Это проверка механизма отката. Отдельно требуется протестировать **вашу реальную транзакцию** из ЛР9 с несколькими связанными изменениями и журналом.

## 9. Фильтры и пагинация
Создайте 12 задач, из них шесть невыполненных.

~~~http
GET /api/tasks?done=false&page=2&limit=3
~~~

Проверьте статус 200, три элемента items, total=6, pages=2, правильный done, отсутствие пересечения ID страниц. Проверьте также ошибки для page=0, sort=unknown, limit=99999, done=maybe.

Тесты должны обращаться к настоящему Express-маршруту, а не к фиктивному массиву.

## 10. Независимость тестов
Каждый тест самостоятельно готовит данные и не зависит от того, какой тест выполнялся раньше. Не используйте постоянный порт 3000, рабочую data.db или ожидание готовности через произвольный setTimeout.

## 11. Команда npm test
В package.json:
~~~json
{
  "scripts": {
    "start": "node server.js",
    "test": "node --test"
  }
}
~~~

Команда npm test запускает тесты и завершится с ошибкой при проваленных проверках. Укажите версию Node.js в README.

## 12. Зачем тестировать ошибки
Если тесты проверяют только успешное создание записи, они не обнаружат ошибки с нулевым количеством, пропущенным ID, неверным фильтром или частично выполненной транзакцией. Каждый исправленный дефект стоит закреплять регрессионным тестом.

---

# Практическая работа №10. Автоматические тесты своего API

Создайте папку internet-technologies/10/. Продолжите проект ЛР9: HTTP-маршруты, интерфейс, фильтрация и транзакции должны остаться рабочими.

## Часть 1. Подготовка
Отделите createApp(db) от запуска listen(). Создайте тестовую SQLite в памяти или временном файле. Не трогайте рабочую базу.

## Часть 2. Тесты
Напишите не менее **12 осмысленных автоматических тестов**:
1. GET списка;
2. GET несуществующей записи → 404;
3. успешный POST;
4. невалидный POST → 400;
5. успешный PATCH;
6. успешный DELETE → 204;
7. фильтрация;
8. сортировка;
9. пагинация с правильными total/pages;
10. невалидный query-параметр → 400;
11. успешная транзакция с проверкой реальных данных;
12. сбой внутри транзакции и полный rollback.

## Часть 3. Проверка устойчивости
Тесты независимы, используют собственные данные. После успеха проверяют SQLite; после сбоя проверяют отсутствие частичных изменений.

## Часть 4. Демонстрация
Покажите npm test, затем временно сломайте одну проверяемую функцию и продемонстрируйте провал теста. Верните правильный код и повторно выполните успешный запуск.

## Что сдавать
~~~text
internet-technologies/10/
  app.js
  server.js
  package.json
  package-lock.json
  .gitignore
  public/
    index.html
    style.css
    app.js
  test/
    api.test.js
    validation.test.js
  README.md
~~~

Можно выделить db-test.js, schema.sql, validation.js. В README: запуск, структура, как изолирована база, список тестов и ожидаемых результатов, скриншоты успешного и намеренно проваленного запуска, доказательство rollback и объяснение, зачем разделены app и server.

**Не засчитывается:** тесты без реальных HTTP-запросов, общая рабочая БД, фиктивные assert.equal(1,1) и проверка транзакции только по статусу ответа.
