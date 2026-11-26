# EDEN Smart Greenhouse — клієнтський проєкт NovaHarvest

> **Статус:** затверджено · версія 1.0 · 27.11.2026
> Єдине джерело вимог і домовленостей для етапів 8–10 (follow-up, Commercial Proposal, Architecture Description, GitHub Projects).
> **Навчальна бізнес-симуляція.** NovaHarvest — вигадане тепличне підприємство; переговори, листування, договір і платежі імітовані.
> Документ згенеровано з `website/assets/js/project-data.js` командою `python tools/build_docs.py`. Ім'я представника клієнта змінюється в одному місці — поле `client.representative` цього файлу.

---

## 1. Клієнт і контекст

| Параметр | Значення |
|---|---|
| Клієнт | NovaHarvest — вирощування овочів у теплицях (вигадане підприємство) |
| Контактна особа | Представник NovaHarvest (ім'я буде визначено) |
| Email у симуляції | contact@novaharvest.example.com |
| Джерело ліда | GreenTech Amsterdam 2027, зустріч 16.06.2027 (див. `CONFERENCE_AND_TRAVEL.md`) |
| Представник EDEN | Ярослав Євсєєнко, CEO / Business Development Manager |

**Поточні проблеми клієнта:**

- Ручне керування поливом
- Ручне керування вентиляцією
- Відсутність централізованого моніторингу
- Несвоєчасне виявлення критичних змін мікроклімату
- Залежність від постійної присутності персоналу

**Запит:** автоматизувати одну теплицю як пілотний проєкт із можливістю майбутнього масштабування.

## 2. Параметри проєкту

| Параметр | Значення |
|---|---|
| Назва | EDEN Smart Greenhouse |
| Комерційна пропозиція | CP-2027-001 від 25.06.2027 |
| Максимальний бюджет клієнта | 15 000 USD |
| Вартість пропозиції | **14 000 USD**, Fixed Price |
| Тривалість | 8 тижнів, чотири двотижневі спринти |
| Початок / завершення | 05.07.2027 / 27.08.2027 |

Бюджет клієнтського проєкту не пов'язаний зі стартовим бюджетом EDEN Technologies (50 000 USD), який залишається без змін.

## 3. Функціональні вимоги

| ID | Вимога | Пріоритет |
|---|---|---|
| FR-01 | Вимірювання температури та вологості повітря | Must |
| FR-02 | Вимірювання вологості ґрунту | Must |
| FR-03 | Автоматичне керування поливом за заданими порогами | Must |
| FR-04 | Автоматичне керування вентиляцією за температурою | Must |
| FR-05 | Ручний та автоматичний режими керування | Must |
| FR-06 | Віддалений моніторинг поточних показників через вебпанель | Must |
| FR-07 | Віддалене керування обладнанням у дозволених межах | Must |
| FR-08 | Налаштування порогів спрацювання та режимів роботи | Must |
| FR-09 | Збереження історії вимірювань | Must |
| FR-10 | Сповіщення про критичні показники та несправності через вебпанель | Must |
| FR-11 | Автономна робота контролера за відсутності мережевого зв'язку | Must |
| FR-12 | Автентифікація користувачів вебпанелі | Must |

## 4. Нефункціональні вимоги

| ID | Характеристика | Показник | Обґрунтування |
|---|---|---|---|
| NFR-01 | Період опитування датчиків | Повітря (температура, вологість) — кожні 10 с; ґрунт — кожні 60 с | Мікроклімат змінюється за хвилини, вологість ґрунту — повільно; частіше опитування не дає користі й збільшує трафік |
| NFR-02 | Час локальної реакції | ≤ 2 с від вимірювання, що перетнуло поріг, до команди на реле — без участі сервера | Рішення ухвалює контролер; 2 с із запасом покривають цикл обробки FreeRTOS-задач |
| NFR-03 | Оновлення вебпанелі | Телеметрія публікується кожні 10 с; нові дані з'являються у панелі ≤ 5 с після надходження на сервер (WebSocket) | Для агронома достатньо оновлення в межах 15 с від вимірювання; частіше — зайве навантаження |
| NFR-04 | Надійність | Безперервна автономна робота автоматики ≥ 72 год без сервера й інтернету; апаратний watchdog перезапускає контролер у разі зависання ≤ 30 с; локальний буфер ≥ 360 записів (≈ 1 год) | 72 год покривають вихідні без персоналу; буфер закриває типові короткі збої Wi-Fi |
| NFR-05 | Безпека | Вхід за логіном і паролем (bcrypt), сесія ≤ 30 хв неактивності, ролі «оператор» / «адміністратор»; MQTT з автентифікацією та ACL; панель доступна лише в локальній мережі або через VPN клієнта; журнал усіх команд | Мінімально достатній рівень для локальної пілотної системи без публічного доступу |
| NFR-06 | Відновлення після перезавантаження | ≤ 30 с після подачі живлення контролер відновлює пороги й режим із NVS; режим MANUAL після перезавантаження повертається в AUTO | Ручні команди тимчасові; безпечніше відновитися в автоматичному режимі з перевіреними порогами |
| NFR-07 | Несправність датчика | 3 поспіль невдалі або недостовірні зчитування (≈ 30 с для повітря, ≈ 3 хв для ґрунту) → FAULT для відповідного механізму: насос OFF; вентиляція — у налаштований безпечний стан (за замовчуванням ON); сповіщення у вебпанелі | Захист від хибних рішень на некоректних даних; для пілоту (липень–серпень) перегрів небезпечніший за переохолодження |
| NFR-08 | Захист обладнання | Полив: цикл ≤ 10 хв, пауза між циклами ≥ 30 хв, ≤ 8 циклів на добу; вентиляція: гістерезис 1,5 °C, ≥ 60 с між перемиканнями; рознесений пуск насоса й вентиляції ≥ 2 с; ручний режим не обходить ці обмеження | Запобігає перезволоженню, частому перемиканню реле та пусковим перевантаженням |
| NFR-09 | Масштабованість | Ідентифікатори об'єкта й теплиці в MQTT-топіках і БД; підключення до 4 контролерів без зміни архітектури; сирі дані — 90 днів, погодинні агрегати — 2 роки | Пілот на одну теплицю з готовністю до розширення без переробки |

## 5. Поза межами поточного замовлення

- Мобільний застосунок
- Штучний інтелект
- Комп'ютерний зір
- Автоматизація декількох теплиць
- Керування опаленням
- Керування освітленням
- Прогнозування врожайності
- Інтеграція з ERP

Будь-яка з цих функцій оцінюється окремо як зміна обсягу (change request) і не входить у 14 000 USD.

## 6. Припущення

- Насос поливу та вентилятори вже встановлені й справні; EDEN підключає керування через реле та контактори.
- Клієнт забезпечує живлення 230 В у місці встановлення шафи та покриття Wi-Fi у теплиці.
- Локальний сервер розміщується в мережі клієнта; віддалений доступ — лише через VPN клієнта (за наявності).
- Клієнт надає доступ до об'єкта для монтажу 23–25.08.2027 і представника для приймання 30.07 і 27.08.2027.
- Якщо 24.08.2027 (День Незалежності України) буде неробочим днем, монтаж T29 зсувається в межах резерву Sprint 4.

## 7. Команда і трудовитрати

Залученість часткова — фахівці не працюють над проєктом повний робочий день усі 8 тижнів.

| Спеціаліст | Роль | Години | Ставка, USD/год | Вартість, USD |
|---|---|---:|---:|---:|
| Ярослав Євсєєнко | CEO / Business Development Manager | 24 | 25 | 600 |
| Хорус Луперкаль | System Architect / Technical Lead | 80 | 35 | 2 800 |
| Лоргар Ауреліан | Embedded Software Engineer | 140 | 25 | 3 500 |
| Корвус Коракс | Hardware & IoT Engineer | 80 | 25 | 2 000 |
| Рогал Дорн | Full-stack / QA Engineer | 120 | 25 | 3 000 |
| **Разом** |  | **444** |  | **11 900** |

Розподіл за спринтами (місткість одного фахівця — 80 год на двотижневий спринт):

| Спеціаліст | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 | Разом |
|---|---:|---:|---:|---:|---:|
| Ярослав Євсєєнко | 12 | 6 | 0 | 6 | 24 |
| Хорус Луперкаль | 36 | 8 | 12 | 24 | 80 |
| Лоргар Ауреліан | 16 | 72 | 28 | 24 | 140 |
| Корвус Коракс | 36 | 12 | 12 | 20 | 80 |
| Рогал Дорн | 0 | 12 | 76 | 32 | 120 |
| **Разом** | **100** | **110** | **128** | **106** | **444** |

## 8. Спринти та контрольні точки

| Спринт | Дати | Мета | Задач | Години |
|---|---|---|---:|---:|
| Sprint 1 | 05.07.2027 – 16.07.2027 | Вимоги, архітектура, обладнання, середовище, прототип стенду | 6 | 100 |
| Sprint 2 | 19.07.2027 – 30.07.2027 | Прошивка: датчики, реле, AUTO/MANUAL/FAULT, алгоритми, захист, MQTT-клієнт | 10 | 110 |
| Sprint 3 | 02.08.2027 – 13.08.2027 | Сервер: Mosquitto, backend, SQLite, вебпанель, автентифікація, історія й сповіщення | 8 | 128 |
| Sprint 4 | 16.08.2027 – 27.08.2027 | Інтеграція, тестування, автономність, розгортання, документація, приймання | 8 | 106 |

| ID | Дата | Контрольна точка |
|---|---|---|
| M1 | 05.07.2027 | Kickoff, старт розробки |
| M2 | 30.07.2027 | Проміжне приймання (прошивка на стенді) · платіж 40 % |
| M3 | 13.08.2027 | Серверна частина та вебпанель готові до інтеграції |
| M4 | 27.08.2027 | Фінальне приймання пілотної системи · платіж 30 % |

## 9. Вартість і графік оплати

| Стаття | Сума, USD |
|---|---:|
| Трудовитрати команди (444 год) | 11 900 |
| Обладнання та комплектуючі | 800 |
| Інфраструктура | 200 |
| Резерв проєкту та комерційна маржа | 1 100 |
| **Разом (Fixed Price)** | **14 000** |

| Платіж | Частка | Сума, USD | Умова |
|---|---:|---:|---|
| Аванс | 30 % | 4 200 | Після підписання договору, до старту 05.07.2027 |
| Проміжний платіж | 40 % | 5 600 | Після завершення Sprint 2 і приймання проміжного результату (30.07.2027) |
| Фінальний платіж | 30 % | 4 200 | Після фінального приймання (27.08.2027) |
| **Разом** | **100 %** | **14 000** |  |

Перевірка: 11 900 + 800 + 200 + 1 100 = 14 000 USD; 4 200 + 5 600 + 4 200 = 14 000 USD. Фактичні надходження коштів у симуляції не відображаються.

## 10. Хронологія угоди (CRM, імітація)

| Дата | Статус воронки | Подія |
|---|---|---|
| 16.06.2027 | Lead | Зустріч на GreenTech Amsterdam 2027 |
| 18.06.2027 | Lead | N1 — перший follow-up: підсумок проблем і запропоноване рішення |
| 21.06.2027 | Qualified Lead | N2 — клієнт підтвердив потреби, бюджет до 15 000 USD і терміни |
| 23.06.2027 | Qualified Lead | N3 — другий follow-up: технічний підхід, 14 000 USD, 8 тижнів |
| 24.06.2027 | Qualified Lead | N4 — запит офіційної комерційної пропозиції |
| 25.06.2027 | Proposal | N5 — надіслано Commercial Proposal CP-2027-001 |
| 26.06.2027 | Negotiation | Телефонне уточнення графіка оплати й критеріїв приймання |
| 28.06.2027 | Won | N6 — клієнт прийняв пропозицію (продаж завершено) |
| 29.06.2027 | Won | N7 — внутрішнє призначення відповідальних |
| 02.07.2027 | Project Kickoff | N8 — узгоджено старт розробки 05.07.2027 |

## 11. Задачі (GitHub Issues)

| ID | Спринт | Задача | Відповідальний | Год | Дати | Залежить від | Вимоги |
|---|---|---|---|---:|---|---|---|
| [T01 (#1)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/1) | S1 | Kickoff і фіналізація вимог та критеріїв приймання | Ярослав Євсєєнко | 12 | 05.07–06.07 | — | FR-01…FR-12 |
| [T02 (#2)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/2) | S1 | Проєктування архітектури та фіксація ADR | Хорус Луперкаль | 24 | 07.07–09.07 | T01 | ADR-01…ADR-08 |
| [T03 (#3)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/3) | S1 | Специфікація MQTT-топіків і формату повідомлень | Хорус Луперкаль | 12 | 12.07–14.07 | T02 | FR-06, FR-07, FR-10 |
| [T04 (#4)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/4) | S1 | Підбір обладнання та специфікація (BOM) | Корвус Коракс | 16 | 07.07–09.07 | T01 | FR-01, FR-02, FR-03, FR-04 |
| [T05 (#5)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/5) | S1 | Середовище розробки ESP-IDF, CI і каркас прошивки | Лоргар Ауреліан | 16 | 07.07–09.07 | T01 | NFR-04 |
| [T06 (#6)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/6) | S1 | Прототип стенду: ESP32, датчики, реле, імітація насоса й вентиляції | Корвус Коракс | 20 | 12.07–16.07 | T04 | FR-01, FR-02, FR-03, FR-04 |
| [T07 (#7)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/7) | S2 | Драйвери датчиків повітря й ґрунту з перевіркою достовірності | Лоргар Ауреліан | 20 | 19.07–21.07 | T05, T06 | FR-01, FR-02, NFR-01, NFR-07 |
| [T08 (#8)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/8) | S2 | Драйвер виконавчих механізмів: реле насоса та вентиляції | Лоргар Ауреліан | 12 | 21.07–22.07 | T09 | FR-03, FR-04 |
| [T09 (#9)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/9) | S2 | Силові ланцюги: реле, контактори, перемикач AUTO/OFF/HAND | Корвус Коракс | 12 | 19.07–21.07 | T06 | FR-03, FR-04, NFR-08 |
| [T10 (#10)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/10) | S2 | Автомат станів AUTO / MANUAL / FAULT | Лоргар Ауреліан | 12 | 23.07–26.07 | T08 | FR-05, ADR-08 |
| [T11 (#11)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/11) | S2 | Локальні алгоритми поливу й вентиляції з гістерезисом | Лоргар Ауреліан | 12 | 26.07–27.07 | T07, T10 | FR-03, FR-04, FR-08, NFR-02 |
| [T12 (#12)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/12) | S2 | Safety Supervisor: несправності датчиків і захисні обмеження | Лоргар Ауреліан | 8 | 27.07–28.07 | T11 | NFR-07, NFR-08 |
| [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13) | S2 | MQTT-клієнт контролера з буфером і LWT | Лоргар Ауреліан | 8 | 28.07–29.07 | T03, T10 | FR-06, FR-07, FR-11, NFR-04 |
| [T14 (#14)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/14) | S2 | Тест-план і тестові сценарії системи | Рогал Дорн | 12 | 19.07–23.07 | T02 | FR-01…FR-12, NFR-01…NFR-09 |
| [T15 (#15)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/15) | S2 | Рев'ю прошивки та інтеграційна перевірка на стенді | Хорус Луперкаль | 8 | 29.07–29.07 | T12, T13 | ADR-02, ADR-06 |
| [T16 (#16)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/16) | S2 | Проміжна демонстрація та приймання результату Sprint 2 | Ярослав Євсєєнко | 6 | 30.07–30.07 | T15 | Milestone M2 |
| [T17 (#17)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/17) | S3 | Локальний сервер і брокер Mosquitto з автентифікацією та ACL | Корвус Коракс | 12 | 02.08–03.08 | T03 | FR-06, NFR-05 |
| [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18) | S3 | Backend Node.js і схема SQLite | Рогал Дорн | 28 | 03.08–06.08 | T17 | FR-06, FR-07, FR-09 |
| [T19 (#19)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/19) | S3 | Налаштування в NVS і відновлення після перезавантаження | Лоргар Ауреліан | 12 | 02.08–04.08 | T11 | FR-08, FR-11, NFR-06, ADR-07 |
| [T20 (#20)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/20) | S3 | Валідація віддалених команд і налаштувань на контролері | Лоргар Ауреліан | 16 | 04.08–09.08 | T13, T19 | FR-07, FR-08, ADR-06 |
| [T21 (#21)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/21) | S3 | Модель безпеки: ролі, ACL MQTT, аудит команд | Хорус Луперкаль | 12 | 04.08–06.08 | T17 | FR-12, NFR-05 |
| [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22) | S3 | Вебпанель: поточні показники, режими, керування, налаштування | Рогал Дорн | 24 | 06.08–11.08 | T18 | FR-05, FR-06, FR-07, FR-08 |
| [T23 (#23)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/23) | S3 | Автентифікація користувачів вебпанелі | Рогал Дорн | 10 | 09.08–10.08 | T18, T21 | FR-12, NFR-05 |
| [T24 (#24)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/24) | S3 | Історія вимірювань і сповіщення у вебпанелі | Рогал Дорн | 14 | 11.08–13.08 | T22 | FR-09, FR-10 |
| [T25 (#25)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/25) | S4 | Наскрізна інтеграція контролера, брокера, backend і вебпанелі | Хорус Луперкаль | 16 | 16.08–18.08 | T20, T24 | FR-01…FR-12 |
| [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S4 | Системне тестування за тест-планом | Рогал Дорн | 22 | 18.08–23.08 | T25, T14 | FR-01…FR-12, NFR-01…NFR-09 |
| [T27 (#27)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/27) | S4 | Перевірка автономної роботи без Wi-Fi і сервера | Лоргар Ауреліан | 12 | 19.08–20.08 | T25 | FR-11, NFR-04 |
| [T28 (#28)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/28) | S4 | Виправлення дефектів прошивки за результатами тестування | Лоргар Ауреліан | 12 | 23.08–25.08 | T26, T27 | NFR-04 |
| [T29 (#29)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/29) | S4 | Монтаж і розгортання пілотної системи в теплиці NovaHarvest | Корвус Коракс | 20 | 23.08–25.08 | T25 | FR-01…FR-04 |
| [T30 (#30)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/30) | S4 | Налаштування сервера на об'єкті та передача доступів | Хорус Луперкаль | 8 | 25.08–26.08 | T28, T29 | NFR-05, NFR-06 |
| [T31 (#31)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/31) | S4 | Документація: інструкції оператора й адміністратора | Рогал Дорн | 10 | 24.08–26.08 | T26 | FR-05…FR-10 |
| [T32 (#32)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/32) | S4 | Фінальне приймання пілотної системи | Ярослав Євсєєнко | 6 | 27.08–27.08 | T30, T31 | Milestone M4 |

## 12. Матриця трасування

| Вимога | Архітектурні компоненти | GitHub Issue | Спринт | Критерій приймання |
|---|---|---|---|---|
| FR-01 | C-SNS, C-COM, S-ING, S-DB | [T04 (#4)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/4), [T06 (#6)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/6), [T07 (#7)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/7), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S4 | Температура й вологість повітря вимірюються кожні 10 с і відображаються в панелі |
| FR-02 | C-SNS | [T04 (#4)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/4), [T06 (#6)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/6), [T07 (#7)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/7), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S4 | Вологість ґрунту вимірюється кожні 60 с, недостовірні значення позначаються як помилка |
| FR-03 | C-CTL, C-ACT, C-SAFE | [T04 (#4)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/4), [T06 (#6)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/6), [T08 (#8)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/8), [T09 (#9)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/9), [T11 (#11)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/11), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S4 | Полив вмикається нижче порогу й вимикається за порогом або лімітом 10 хв |
| FR-04 | C-CTL, C-ACT, C-SAFE | [T04 (#4)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/4), [T06 (#6)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/6), [T08 (#8)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/8), [T09 (#9)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/9), [T11 (#11)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/11), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S4 | Вентиляція вмикається вище порогу температури з гістерезисом 1,5 °C |
| FR-05 | C-MODE, S-WEB | [T10 (#10)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/10), [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S2, S3, S4 | Перемикання AUTO/MANUAL з панелі; MANUAL повертається в AUTO через 30 хв |
| FR-06 | C-COM, S-BRK, S-ING, S-API, S-WEB | [T03 (#3)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/3), [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13), [T17 (#17)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/17), [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18), [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S3, S4 | Показники в панелі оновлюються ≤ 5 с після надходження на сервер |
| FR-07 | S-API, C-CMD, C-SAFE, S-WEB | [T03 (#3)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/3), [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13), [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18), [T20 (#20)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/20), [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S2, S3, S4 | Ручна команда виконується з ack ≤ 2 с і не перевищує захисні ліміти |
| FR-08 | S-WEB, S-API, C-CMD, C-CFG | [T11 (#11)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/11), [T19 (#19)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/19), [T20 (#20)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/20), [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S2, S3, S4 | Нові пороги застосовуються після валідації й зберігаються після перезавантаження |
| FR-09 | S-ING, S-DB, S-WEB | [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18), [T24 (#24)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/24), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S3, S4 | Історія за 7 днів відкривається ≤ 3 с; сирі дані зберігаються 90 днів |
| FR-10 | S-ALR, S-WEB, C-SAFE | [T03 (#3)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/3), [T24 (#24)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/24), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S1, S3, S4 | Критичний показник або несправність з'являється в панелі ≤ 15 с |
| FR-11 | C-CTL, C-COM, C-CFG | [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13), [T19 (#19)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/19), [T27 (#27)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/27), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S2, S3, S4 | 72 год автоматики без Wi-Fi і сервера; буфер передається після відновлення |
| FR-12 | S-AUTH, S-API, S-WEB | [T21 (#21)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/21), [T23 (#23)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/23), перевірка [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) | S3, S4 | Без входу дані й команди недоступні; сесія завершується через 30 хв неактивності |

Репозиторій: https://github.com/YaroslavYevseenko/eden-smart-greenhouse · GitHub Project: https://github.com/users/YaroslavYevseenko/projects/1
