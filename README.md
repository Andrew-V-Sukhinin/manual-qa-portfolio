# 🧪 QA Manual Engineer — Навчальний репозиторій та портфоліо

Вітаю! Цей репозиторій містить систематизовані теоретичні конспекти, практичні завдання, тестову документацію (чек-листи, тест-кейси, RTM), баг-репорти, SQL-скрипти, колекції Postman та підсумковий дипломний проєкт за 4-місячною програмою підготовки **QA Manual Engineer** (75 навчальних днів).

---

## 🛠️ Стек та інструменти

* **Test Management & Bug Tracking:** Jira, Qase.io
* **Test Design & Documentation:** Equivalence Partitioning (EP), Boundary Value Analysis (BVA), Decision Table, Pairwise (Microsoft PICT), State Transition, Error Guessing, RTM, Test Plan, Test Summary Report
* **Web, API & Traffic Analysis:** Postman (JS-автотести `pm.test`, JSON Schema Validation), Chrome DevTools, Charles Proxy / Fiddler, Swagger (OpenAPI), REST / SOAP / gRPC
* **Databases & CLI:** PostgreSQL (DBeaver), SQL (`JOIN`, `GROUP BY`, `HAVING`, Subqueries), Git / GitHub (Git Flow), Linux / Bash, Docker
* **Mobile QA:** Android Studio (AVD), ADB (`logcat`), HIG & Material Design

---

## 🚀 Ключові практичні артефакти (Вітрина портфоліо)

> Швидкий доступ до виконаних практичних робіт та реальних QA-артефактів *(посилання додаються по мірі виконання практичних блоків)*:

* **Управління процесами та Jira:**
  * [Налаштування Scrum-дошки, колонок та кастомного Workflow (Epic, User Story, Task, Bug)](./01-sdlc-agile-and-jira/notes/day-05.md)
  * [Декомпозиція епіків, написання User Story та Acceptance Criteria (Rule-oriented та BDD / Gherkin)](./01-sdlc-agile-and-jira/notes/day-06.md)
  * [Налаштування зв'язків задач (`is blocked by`, `relates to`) та JQL-пошук заблокованих задач у проєкті `ECP`](./01-sdlc-agile-and-jira/notes/day-09.md)
* **Тест-дизайн та документація:**
  * [Статичне тестування та рев'ю UI/UX-макетів у Figma (специфікації компонента, пошук дефектів та QA-коментарі)](./01-sdlc-agile-and-jira/notes/day-07.md)
  * [Матриця рівнів та видів тестування за ISTQB для картки `ECP-9` (додавання товару в кошик)](./01-sdlc-agile-and-jira/notes/day-14.md)
  * Матриці тест-дизайну: EP, BVA, Decision Table, Pairwise (PICT), State Transition
  * Чек-листи, тест-кейси (Smoke, Sanity, Regression) та матриця покриття RTM у Qase.io
  * Баг-репорти та життєвий цикл дефектів
* **Технічний стек (Git, SQL, API, Mobile):**
  * Робота з Git / GitHub, гілки, Pull Request та вирішення конфліктів злиття
  * Збірка SQL-запитів (`JOIN`, агрегації, підзапити) у PostgreSQL
  * Колекція REST API + JS-автотести та JSON Schema Validation у Postman
  * Перехоплення та модифікація трафіку в Charles Proxy, аналіз логів ADB
* **Дипломний проєкт:**
  * Наскрізне тестування інтернет-магазину зі Swagger API: Test Plan, E2E-сценарії, баг-репорти та Test Summary Report

---

## 📋 Програма та трекер прогресу

### 🟦 Модуль 1. Процеси розробки, Jira та фундамент теорії QA (Дні 01–15)
- [x] [**День 01:** Вступ до SDLC та класичні моделі розробки ПЗ (Waterfall, V-Model, Spiral, Hybrid)](./01-sdlc-agile-and-jira/notes/day-01.md)
- [x] [**День 02:** Філософія та цінності Agile, фреймворк Scrum та метод Kanban](./01-sdlc-agile-and-jira/notes/day-02.md)
- [x] [**День 03:** Ролі та Scrum-церемонії](./01-sdlc-agile-and-jira/notes/day-03.md)
- [x] [**День 04:** Артефакти Scrum та критерії готовності і приймання задач (DoR / DoD)](./01-sdlc-agile-and-jira/notes/day-04.md)
- [x] [**День 05:** Налаштування та кастомізація Jira](./01-sdlc-agile-and-jira/notes/day-05.md)
- [x] [**День 06:** Написання User Story та Acceptance Criteria](./01-sdlc-agile-and-jira/notes/day-06.md)
- [x] [**День 07:** Практика з тестування вимог та макетів у Figma](./01-sdlc-agile-and-jira/notes/day-07.md)
- [x] [**День 08:** Оцінка задач (Estimation, Story Points, Planning Poker)](./01-sdlc-agile-and-jira/notes/day-08.md)
- [x] [**День 09:** Метрики Agile, зв'язки задач та JQL-пошук](./01-sdlc-agile-and-jira/notes/day-09.md)
- [x] [**День 10:** Базова термінологія QA та етапи виникнення збоїв](./01-sdlc-agile-and-jira/notes/day-10.md)
- [x] [**День 11:** 7 фундаментальних принципів тестування](./01-sdlc-agile-and-jira/notes/day-11.md)
- [x] [**День 12:** Життєвий цикл тестування (STLC) та інтеграція з SDLC](./01-sdlc-agile-and-jira/notes/day-12.md)
- [x] [**День 13:** Класифікація видів тестування. Частина 1 (Функціональне/Нефункціональне, Статичне / Динамичне, Black / Gray / White Box)](./01-sdlc-agile-and-jira/notes/day-13.md)
- [x] [**День 14:** Класифікація видів тестування. Частина 2 (Рівні тестування)](./01-sdlc-agile-and-jira/notes/day-14.md)
- [ ] [**День 15:** Нефункціональні види: Навантажувальне тестування (Load, Stress, Stability, Volume)](./01-sdlc-agile-and-jira/notes/day-15.md)

### 🟩 Модуль 2. Тест-дизайн, документація, баг-репорти, Linux та Git (Дні 16–35)
- [ ] [**День 16:** Еквівалентне розділення (EP)](./02-test-design-and-docs/notes/day-16.md)
- [ ] [**День 17:** Аналіз граничних значень (BVA)](./02-test-design-and-docs/notes/day-17.md)
- [ ] [**День 18:** Практикум з EP & BVA](./02-test-design-and-docs/notes/day-18.md)
- [ ] [**День 19:** Таблиці прийняття рішень (Decision Table)](./02-test-design-and-docs/notes/day-19.md)
- [ ] [**День 20:** Попарне тестування (Pairwise) та Microsoft PICT](./02-test-design-and-docs/notes/day-20.md)
- [ ] [**День 21:** Діаграма переходу станів (State Transition)](./02-test-design-and-docs/notes/day-21.md)
- [ ] [**День 22:** Передбачення помилок (Error Guessing), чек-листи та TMS Qase.io](./02-test-design-and-docs/notes/day-22.md)
- [ ] [**День 23:** Написання та експорт чек-листів, RTM](./02-test-design-and-docs/notes/day-23.md)
- [ ] [**День 24:** Анатомія тест-кейсу](./02-test-design-and-docs/notes/day-24.md)
- [ ] [**День 25:** Практикум з тест-кейсів у Qase.io (Smoke, Sanity, Regression)](./02-test-design-and-docs/notes/day-25.md)
- [ ] [**День 26:** Структура баг-репорту](./02-test-design-and-docs/notes/day-26.md)
- [ ] [**День 27:** Severity vs Priority](./02-test-design-and-docs/notes/day-27.md)
- [ ] [**День 28:** Життєвий цикл дефекту (Bug Lifecycle)](./02-test-design-and-docs/notes/day-28.md)
- [ ] [**День 29:** Основи роботи в CLI Linux/Bash](./03-linux-and-git/notes/day-29.md)
- [ ] [**День 30:** Вступ до локального контролю версій (Git)](./03-linux-and-git/notes/day-30.md)
- [ ] [**День 31:** Віддалений сервер Git та GitHub](./03-linux-and-git/notes/day-31.md)
- [ ] [**День 32:** Гілки в Git та вирішення конфліктів злиття (Merge Conflict)](./03-linux-and-git/notes/day-32.md)
- [ ] [**День 33:** Концепція Git Flow та Pull Request](./03-linux-and-git/notes/day-33.md)
- [ ] [**День 34:** Просунуті команди Git (`rebase`, `stash`, `reset`, `revert`)](./03-linux-and-git/notes/day-34.md)
- [ ] [**День 35:** Підсумковий контроль з Git](./03-linux-and-git/notes/day-35.md)

### 🟨 Модуль 3. Реляційні бази даних та просунутий SQL для QA (Дні 36–50)
- [ ] [**День 36:** Реляційні бази даних, типи даних та ключі (PK / FK)](./04-sql-databases/notes/day-36.md)
- [ ] [**День 37:** Встановлення оточення (PostgreSQL + DBeaver) та ER-діаграми](./04-sql-databases/notes/day-37.md)
- [ ] [**День 38:** Конструювання простих `SELECT`-запитів](./04-sql-databases/notes/day-38.md)
- [ ] [**День 39:** Базова фільтрація даних через `WHERE`](./04-sql-databases/notes/day-39.md)
- [ ] [**День 40:** Комбінування умов фільтрації (`AND`, `OR`, `NOT`)](./04-sql-databases/notes/day-40.md)
- [ ] [**День 41:** Розширені оператори фільтрації (`LIKE`, `ILIKE`, `IN`, `BETWEEN`)](./04-sql-databases/notes/day-41.md)
- [ ] [**День 42:** Сортування даних (`ORDER BY`)](./04-sql-databases/notes/day-42.md)
- [ ] [**День 43:** Робота з невизначеними значеннями (`NULL`, `COALESCE`)](./04-sql-databases/notes/day-43.md)
- [ ] [**День 44:** Математична агрегація даних (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`)](./04-sql-databases/notes/day-44.md)
- [ ] [**День 45:** Групування рядків (`GROUP BY`)](./04-sql-databases/notes/day-45.md)
- [ ] [**День 46:** Фільтрація згрупованих даних (`HAVING`)](./04-sql-databases/notes/day-46.md)
- [ ] [**День 47:** Концепція об'єднання таблиць (`INNER JOIN`)](./04-sql-databases/notes/day-47.md)
- [ ] [**День 48:** Зовнішні об'єднання (`LEFT JOIN` та `RIGHT JOIN`)](./04-sql-databases/notes/day-48.md)
- [ ] [**День 49:** Складні типи об'єднань (`FULL OUTER JOIN`, `CROSS JOIN`)](./04-sql-databases/notes/day-49.md)
- [ ] [**День 50:** Підзапити (Subqueries) та оператори `EXISTS`, `ANY`, `ALL`](./04-sql-databases/notes/day-50.md)

### 🟥 Модуль 4. Мережі, DevTools, API, Docker та дипломний проєкт (Дні 51–75)
- [ ] [**День 51:** Глибокий розбір Клієнт-Серверної архітектури та DNS](./05-web-devtools-docker/notes/day-51.md)
- [ ] [**День 52:** Протоколи HTTP/HTTPS та TLS Handshake](./05-web-devtools-docker/notes/day-52.md)
- [ ] [**День 53:** Панель Chrome DevTools: вкладка Elements, DOM, XPath та CSS-селектори](./05-web-devtools-docker/notes/day-53.md)
- [ ] [**День 54:** Chrome DevTools: Console та Application (Storage, Cookies)](./05-web-devtools-docker/notes/day-54.md)
- [ ] [**День 55:** Аналіз мережевого трафіку (Network) та помилки CORS](./05-web-devtools-docker/notes/day-55.md)
- [ ] [**День 56:** Мікросервісна архітектура та Docker для QA](./05-web-devtools-docker/notes/day-56.md)
- [ ] [**День 57:** Принципи REST API та брокери повідомлень (Kafka/RabbitMQ)](./05-web-devtools-docker/notes/day-57.md)
- [ ] [**День 58:** Специфікація та валідація формату JSON](./05-web-devtools-docker/notes/day-58.md)
- [ ] [**День 59:** Коди відповідей сервера (HTTP Status Codes)](./05-web-devtools-docker/notes/day-59.md)
- [ ] [**День 60:** Теорія SOAP та gRPC API](./05-web-devtools-docker/notes/day-60.md)
- [ ] [**День 61:** Знайомство з Postman (Collections, Environments, змінні)](./06-api-postman/notes/day-61.md)
- [ ] [**День 62:** Тестування GET/POST запитів у Postman](./06-api-postman/notes/day-62.md)
- [ ] [**День 63:** Вступ до JS-автотестування в Postman (`pm.test`)](./06-api-postman/notes/day-63.md)
- [ ] [**День 64:** Автотести на валідацію контенту та часу відповіді в Postman](./06-api-postman/notes/day-64.md)
- [ ] [**День 65:** Наскрізний CRUD, JSON Schema Validation та Collection Runner](./06-api-postman/notes/day-65.md)
- [ ] [**День 66:** Специфіка Mobile QA та гайдлайни (HIG та Material Design)](./07-mobile-and-charles/notes/day-66.md)
- [ ] [**День 67:** Розгортання емуляторів Android (Android Studio, AVD, BrowserStack)](./07-mobile-and-charles/notes/day-67.md)
- [ ] [**День 68:** Тестування мобільних жестів та оточення](./07-mobile-and-charles/notes/day-68.md)
- [ ] [**День 69:** Тестування переривань (Interrupt Testing) та основи веб-безпеки (OWASP Top 10)](./07-mobile-and-charles/notes/day-69.md)
- [ ] [**День 70:** Клієнтські логи (ADB) та просунутий Charles Proxy / Fiddler](./07-mobile-and-charles/notes/day-70.md)
- [ ] [**День 71:** Старт дипломного проєкту: Декомпозиція та Test Plan](./08-diploma-project/notes/day-71.md)
- [ ] [**День 72:** Наскрізне проєктування тестів (UI, API, SQL) та RTM](./08-diploma-project/notes/day-72.md)
- [ ] [**День 73:** Виконання тестів та локалізація багів (DevTools, ADB, Charles Proxy)](./08-diploma-project/notes/day-73.md)
- [ ] [**День 74:** Test Summary Report та рефакторинг портфоліо](./08-diploma-project/notes/day-74.md)
- [ ] [**День 75:** Фінальний аудит: CI/CD, підготовка резюме та підсумкова перевірка](./08-diploma-project/notes/day-75.md)