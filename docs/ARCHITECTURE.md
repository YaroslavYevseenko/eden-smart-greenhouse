# Architecture Description — EDEN Smart Greenhouse

> Версія 1.0 · 27.11.2026 · автор: Хорус Луперкаль, System Architect / Technical Lead, EDEN Technologies
> Клієнт: NovaHarvest · Комерційна пропозиція CP-2027-001 · план реалізації 05.07–27.08.2027
> **SIMULATION / НАВЧАЛЬНИЙ ЗРАЗОК.** Архітектурна документація навчальної бізнес-симуляції. Система ще не реалізована; документ описує плановану архітектуру.

---

## 1. Призначення системи

EDEN Smart Greenhouse — пілотна система моніторингу й автоматизації однієї теплиці NovaHarvest: вимірювання мікроклімату й вологості ґрунту, автоматичне керування поливом і вентиляцією, вебпанель для моніторингу, налаштувань і ручного керування, історія вимірювань і сповіщення. Автоматика працює на контролері й не залежить від сервера та інтернету.

## 2. Зацікавлені сторони

| Сторона | Інтерес |
|---|---|
| Представник NovaHarvest (NovaHarvest) | Пілот у межах бюджету й термінів, можливість масштабування |
| Агроном / оператор | Поточні показники, сповіщення, ручне керування |
| Адміністратор NovaHarvest | Користувачі, пороги, резервні копії |
| Команда EDEN Technologies | Здійсненна архітектура, тестованість, підтримка |
| Інженер підтримки EDEN | Діагностика через VPN клієнта (опційно) |

## 3. Вимоги

### 3.1 Функціональні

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

### 3.2 Нефункціональні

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

### 3.3 Поза межами

- Мобільний застосунок
- Штучний інтелект
- Комп'ютерний зір
- Автоматизація декількох теплиць
- Керування опаленням
- Керування освітленням
- Прогнозування врожайності
- Інтеграція з ERP

## 4. Архітектурні обмеження

- Бюджет 14 000 USD (Fixed Price), 8 тижнів, 444 год команди з п'яти осіб.
- Одна теплиця, наявні насос і вентиляція; підключення лише через реле й контактори.
- Сервер розміщується локально в мережі клієнта; публічного доступу з інтернету немає.
- Апаратна база — ESP32; друга MCU не використовується (ADR-01).
- Ручний режим і віддалені команди не можуть обійти захисні обмеження.

## 5. Обґрунтування вибору технологій

| Технологія | Роль | Чому |
|---|---|---|
| ESP32 | Контролер | Вбудований Wi-Fi, двоядерний CPU, NVS, достатньо GPIO/ADC/I²C, низька вартість |
| FreeRTOS (ESP-IDF) | ОС контролера | Детерміновані задачі для опитування, керування й зв'язку; watchdog |
| C / C++ | Прошивка | Нативна підтримка ESP-IDF, контроль ресурсів |
| SHT41 | Повітря | Цифровий I²C, точність ±0,2 °C, стабільність |
| Ємнісні датчики ґрунту | Ґрунт | Не корозують, прості в калібруванні |
| Реле з оптоізоляцією + контактори | Виконавчі механізми | Гальванічна розв'язка контролера й силової частини |
| Wi-Fi + MQTT | Зв'язок | Наявна мережа клієнта; легкий протокол, QoS, retained, LWT |
| Mosquitto | Брокер | Зрілий, легкий, автентифікація й ACL |
| Node.js | Backend | Один стек JS з вебпанеллю, MQTT і WebSocket |
| SQLite | Сховище | Один вузол, простий бекап, достатня продуктивність для пілоту |
| HTML / CSS / JavaScript | Вебпанель | Без збірки й фреймворків, працює в будь-якому браузері |

## 6. C4 Context Diagram

```mermaid
flowchart LR
  op["<b>Оператор / агроном</b><br/>персонал NovaHarvest"]
  adm["<b>Адміністратор</b><br/>NovaHarvest"]
  sup["<b>Інженер підтримки EDEN</b><br/>за запитом, через VPN клієнта"]
  sys["<b>EDEN Smart Greenhouse</b><br/>моніторинг і автоматизація<br/>поливу та вентиляції однієї теплиці"]
  env["<b>Мікроклімат і ґрунт</b><br/>теплиця NovaHarvest"]
  eq["<b>Наявне обладнання</b><br/>насос поливу · вентиляція"]
  op -->|"моніторинг, ручні команди<br/>вебпанель у локальній мережі"| sys
  adm -->|"користувачі, пороги, режими"| sys
  sup -.->|"супровід (опційно)"| sys
  env -->|"температура, вологість<br/>повітря і ґрунту"| sys
  sys -->|"керування через<br/>реле та контактори"| eq
  classDef person fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef system fill:#102820,stroke:#102820,color:#FFFFFF
  classDef ext fill:#E6EDE7,stroke:#5FA57E,color:#17231C
  class op,adm,sup person
  class sys system
  class env,eq ext
```

## 7. C4 Container Diagram

```mermaid
flowchart LR
  web["<b>Вебпанель</b><br/>HTML / CSS / JavaScript<br/>браузер оператора"]
  subgraph site["Об'єкт NovaHarvest · локальна мережа"]
    subgraph gh["Теплиця · шафа IP65"]
      sens["<b>Датчики</b><br/>SHT41 · 2 × ґрунт"]
      ctrl["<b>Контролер ESP32</b><br/>C/C++ · FreeRTOS<br/>локальна автоматика"]
      act["<b>Реле та контактори</b><br/>насос · вентиляція"]
    end
    subgraph srv["Локальний сервер · Linux"]
      brk["<b>Mosquitto</b><br/>MQTT-брокер<br/>автентифікація + ACL"]
      be["<b>Node.js backend</b><br/>Ingest · REST / WebSocket<br/>Auth · Alerts"]
      db[("<b>SQLite</b><br/>історія, події,<br/>користувачі")]
    end
  end
  sens -->|"I²C / ADC"| ctrl
  ctrl -->|"GPIO через оптоізоляцію"| act
  ctrl <-->|"MQTT · Wi-Fi · QoS 0/1"| brk
  brk <-->|"MQTT"| be
  be -->|"SQL"| db
  web <-->|"HTTP + WebSocket<br/>LAN / VPN клієнта"| be
  classDef dark fill:#102820,stroke:#102820,color:#FFFFFF
  classDef box fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef ext fill:#E6EDE7,stroke:#5FA57E,color:#17231C
  class ctrl dark
  class brk,be,db,web box
  class sens,act ext
```

## 8. Component Diagram — embedded-контролер

```mermaid
flowchart TB
  hw["SHT41 ·<br/>датчики ґрунту"]
  subgraph esp["ESP32 · FreeRTOS"]
    direction TB
    sns["<b>Sensor Manager</b><br/>опитування, фільтр,<br/>достовірність"]
    mode["<b>Mode Manager</b><br/>AUTO / MANUAL / FAULT"]
    cfg[("<b>Config Store</b><br/>NVS · версія · CRC")]
    ctl["<b>Control Engine</b><br/>пороги, гістерезис"]
    safe["<b>Safety Supervisor</b><br/>ліміти, паузи,<br/>безпечні стани"]
    act["<b>Actuator Driver</b><br/>реле насоса<br/>й вентиляції"]
    com["<b>MQTT Client</b><br/>буфер · LWT"]
    cmd["<b>Command Validator</b><br/>формат, діапазон,<br/>режим"]
    hlt["<b>Health Monitor</b><br/>watchdog"]
  end
  relays["Реле →<br/>контактори"]
  brk[("Mosquitto")]
  hw --> sns
  sns -->|"вимірювання"| ctl
  mode -->|"режим"| ctl
  cfg -->|"пороги, ліміти"| ctl
  ctl -->|"запит ON / OFF"| safe
  safe -->|"дозволена дія"| act
  act --> relays
  sns -.->|"телеметрія"| com
  safe -.->|"стан, сповіщення"| com
  hlt -.->|"статус"| com
  com <-->|"MQTT"| brk
  com -->|"команди"| cmd
  cmd -->|"режим"| mode
  cmd -->|"налаштування"| cfg
  cmd -->|"ручна дія"| safe
  classDef core fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef crit fill:#102820,stroke:#102820,color:#FFFFFF
  classDef ext fill:#E6EDE7,stroke:#5FA57E,color:#17231C
  class sns,mode,ctl,act,cfg,cmd,com,hlt core
  class safe crit
  class hw,relays,brk ext
```

| ID | Компонент | Розміщення | Відповідальність |
|---|---|---|---|
| C-SNS | Sensor Manager | Контролер ESP32 | Опитування SHT41 та датчиків ґрунту, фільтрація, перевірка достовірності |
| C-ACT | Actuator Driver | Контролер ESP32 | Керування реле насоса й вентиляції, зворотний стан |
| C-CTL | Control Engine | Контролер ESP32 | Порогові правила поливу та вентиляції з гістерезисом |
| C-MODE | Mode Manager | Контролер ESP32 | Автомат станів AUTO / MANUAL / FAULT |
| C-SAFE | Safety Supervisor | Контролер ESP32 | Ліміти тривалості, паузи, рознесений пуск, безпечні стани |
| C-CFG | Config Store | Контролер ESP32 | Налаштування в NVS з версією та контрольною сумою |
| C-COM | MQTT Client | Контролер ESP32 | Публікація телеметрії, буфер, прийом команд, LWT |
| C-CMD | Command Validator | Контролер ESP32 | Перевірка формату, діапазонів і дозволів команд |
| C-HLT | Health Monitor | Контролер ESP32 | Watchdog, діагностика, стан Wi-Fi / MQTT |
| S-BRK | MQTT Broker (Mosquitto) | Локальний сервер | Обмін повідомленнями, автентифікація, ACL |
| S-ING | Telemetry Ingest | Локальний сервер · Node.js | Приймання телеметрії, стану й сповіщень, запис у SQLite |
| S-API | REST / WebSocket API | Локальний сервер · Node.js | Дані для панелі, команди з валідацією, журнал |
| S-AUTH | Auth Service | Локальний сервер · Node.js | Вхід, сесії, ролі |
| S-ALR | Alert Service | Локальний сервер · Node.js | Правила сповіщень про критичні показники й несправності |
| S-DB | SQLite Database | Локальний сервер | Вимірювання, агрегати, події, команди, користувачі |
| S-WEB | Web Panel | Браузер користувача | HTML/CSS/JS: моніторинг, керування, налаштування, історія |

## 9. Апаратна архітектура

```mermaid
flowchart LR
  psu["<b>БЖ 24 / 5 В</b><br/>DIN-рейка"]
  sht["<b>SHT41</b><br/>повітря · I²C"]
  s1["<b>Датчик ґрунту 1</b><br/>ADC1"]
  s2["<b>Датчик ґрунту 2</b><br/>ADC1"]
  esp["<b>ESP32</b><br/>контролер"]
  r1["<b>Реле K1</b><br/>оптоізоляція"]
  r2["<b>Реле K2</b><br/>оптоізоляція"]
  km1["<b>Контактор KM1</b>"]
  km2["<b>Контактор KM2</b>"]
  pump["<b>Насос поливу</b><br/>наявний"]
  fan["<b>Вентиляція</b><br/>наявна"]
  sw["<b>Перемикач</b><br/>AUTO / OFF / HAND"]
  es["<b>Аварійна кнопка</b>"]
  ap["Wi-Fi точка доступу<br/>NovaHarvest"]
  psu --> esp
  sht --> esp
  s1 --> esp
  s2 --> esp
  esp -->|"GPIO"| r1 --> km1 --> pump
  esp -->|"GPIO"| r2 --> km2 --> fan
  sw -->|"ланцюг керування"| km1
  sw -->|"ланцюг керування"| km2
  es -->|"розрив ланцюга"| km1
  es -->|"розрив ланцюга"| km2
  esp -.->|"Wi-Fi"| ap
  classDef ctrl fill:#102820,stroke:#102820,color:#FFFFFF
  classDef box fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef ext fill:#E6EDE7,stroke:#5FA57E,color:#17231C
  classDef safety fill:#FFF6D6,stroke:#C9A227,stroke-width:2px,color:#5C4A07
  class esp ctrl
  class psu,sht,s1,s2,r1,r2,km1,km2 box
  class pump,fan,ap ext
  class sw,es safety
```

- Живлення 24/5 В на DIN-рейці; ESP32 і датчики — 3,3 В від стабілізатора плати.
- SHT41 у радіаційному екрані на висоті рослин; два датчики ґрунту в різних частинах грядки (середнє значення, перевірка розбіжності).
- Реле з оптоізоляцією керують котушками контакторів KM1 (насос) і KM2 (вентиляція).
- Перемикач AUTO/OFF/HAND і аварійна кнопка діють у ланцюзі керування контакторами незалежно від ПЗ.
- Під час старту всі виходи GPIO у стані OFF до завантаження налаштувань.

## 10. Програмна архітектура

**Контролер (FreeRTOS-задачі):** `sensor_task` (10 с / 60 с), `control_task` (події від датчиків і команд), `safety_task` (ліміти й таймери), `mqtt_task` (зв'язок і буфер), `health_task` (watchdog, діагностика). Взаємодія — через черги FreeRTOS; конфігурація — через Config Store.

**Сервер:** Node.js-процес `eden-backend` із модулями Ingest (MQTT → SQLite), API (REST + WebSocket), Auth (сесії, ролі), Alerts (правила сповіщень). Mosquitto — окремий сервіс. Вебпанель — статичні файли, які віддає backend.

## 11. Deployment Diagram

```mermaid
flowchart LR
  subgraph gh["Теплиця · шафа IP65"]
    esp["«device» ESP32<br/>прошивка eden-gh-fw<br/>FreeRTOS"]
  end
  subgraph lan["Локальна мережа NovaHarvest"]
    ap["Wi-Fi точка доступу"]
    subgraph pi["«device» Локальний сервер · Linux"]
      mq["«service» mosquitto<br/>:1883 · auth + ACL"]
      node["«service» eden-backend<br/>Node.js · :8080"]
      sq[("eden.db · SQLite")]
      bak["резервна копія<br/>щодоби"]
    end
    pc["«device» ПК / планшет<br/>оператора · браузер"]
  end
  vpn["VPN клієнта<br/>опційно"]
  esp -->|"Wi-Fi · MQTT"| ap
  ap --> mq
  mq <-->|"MQTT"| node
  node --> sq
  sq --> bak
  pc -->|"HTTP + WebSocket :8080"| node
  vpn -.->|"віддалений доступ"| node
  classDef dev fill:#102820,stroke:#102820,color:#FFFFFF
  classDef svc fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef ext fill:#E6EDE7,stroke:#5FA57E,color:#17231C
  class esp dev
  class mq,node,sq,bak,pc svc
  class ap,vpn ext
```

## 12. Діаграми послідовності

### 12.1 Автоматичний полив

```mermaid
sequenceDiagram
  participant S as Sensor Manager
  participant C as Control Engine
  participant F as Safety Supervisor
  participant A as Actuator Driver
  participant M as MQTT Client
  participant B as Backend
  S->>C: вологість ґрунту 28 % (поріг 30 %)
  C->>F: запит: полив ON
  F->>F: пауза ≥ 30 хв, циклів < 8, рознесений пуск
  F->>A: насос ON (ліміт 10 хв)
  A-->>M: стан pump = ON
  M-->>B: state + telemetry (якщо є зв'язок)
  Note over C,A: Рішення ухвалює контролер — сервер не потрібен
  S->>C: вологість 36 % (поріг + гістерезис)
  C->>F: запит: полив OFF
  F->>A: насос OFF
  A-->>M: стан pump = OFF
```

### 12.2 Віддалена команда з вебпанелі

```mermaid
sequenceDiagram
  actor O as Оператор
  participant W as Вебпанель
  participant API as Backend API
  participant BR as Mosquitto
  participant V as Command Validator
  participant F as Safety Supervisor
  O->>W: «Увімкнути вентиляцію»
  W->>API: POST /api/commands (сесія)
  API->>API: автентифікація, роль, JSON-схема, журнал
  API->>BR: publish …/cmd (QoS 1)
  BR->>V: команда
  V->>V: формат, діапазон, режим MANUAL
  V->>F: fan ON
  F-->>V: дозволено або відхилено (ліміти)
  V->>BR: publish …/cmd/ack {result}
  BR->>API: ack
  API-->>W: результат (WebSocket)
  Note over W,F: Панель не має прямого доступу до реле (ADR-06)
```

### 12.3 Втрата Wi-Fi та автономна робота

```mermaid
sequenceDiagram
  participant C as Контролер ESP32
  participant BR as Mosquitto
  participant B as Backend
  participant W as Вебпанель
  C--xBR: Wi-Fi втрачено
  BR->>B: LWT status = offline
  B->>W: сповіщення «контролер offline»
  loop Автономна робота (≥ 72 год)
    C->>C: вимірювання, автоматика, ліміти
    C->>C: буфер телеметрії (≤ 360 записів)
  end
  C->>BR: зв'язок відновлено: status = online
  C->>BR: передача буфера
  BR->>B: телеметрія → SQLite
  B->>W: сповіщення закрито
```

### 12.4 Несправність датчика

```mermaid
sequenceDiagram
  participant S as Sensor Manager
  participant MM as Mode Manager
  participant F as Safety Supervisor
  participant A as Actuator Driver
  participant M as MQTT Client
  S->>S: 3 поспіль невдалі зчитування датчика ґрунту
  S->>MM: несправність: soil
  MM->>MM: полив → FAULT
  MM->>F: безпечний стан поливу
  F->>A: насос OFF, блокування поливу
  A-->>M: стан pump = OFF, mode = FAULT
  M-->>M: alert sensor_fault (QoS 1)
  Note over S,F: Вентиляція продовжує роботу в AUTO
  S->>S: 3 поспіль валідні зчитування
  S->>MM: датчик відновлено
  MM->>MM: полив → AUTO
```

## 13. Діаграма станів AUTO / MANUAL / FAULT

```mermaid
flowchart TB
  start(("●")) --> BOOT
  BOOT(["<b>BOOT</b><br/>виходи OFF"])
  AUTO(["<b>AUTO</b><br/>автоматика за порогами"])
  MANUAL(["<b>MANUAL</b><br/>ручні команди"])
  FAULT(["<b>FAULT</b><br/>безпечний стан механізму"])
  BOOT -->|"налаштування з NVS<br/>(або заводські + сповіщення)"| AUTO
  AUTO -->|"валідна команда оператора"| MANUAL
  MANUAL -->|"команда · 30 хв без дій ·<br/>перезавантаження"| AUTO
  AUTO -->|"3 невдалі зчитування датчика"| FAULT
  MANUAL -->|"3 невдалі зчитування датчика"| FAULT
  FAULT -->|"3 валідні зчитування"| AUTO
  n1["Захисні ліміти Safety Supervisor<br/>діють і в ручному режимі"]
  n2["Окремо для поливу й вентиляції.<br/>Полив: насос OFF.<br/>Вентиляція: налаштований безпечний стан.<br/>Ручні команди відхиляються."]
  MANUAL -.- n1
  FAULT -.- n2
  classDef st fill:#FFFFFF,stroke:#247A52,stroke-width:2px,color:#17231C
  classDef auto fill:#102820,stroke:#102820,color:#FFFFFF
  classDef fault fill:#FFF6D6,stroke:#C9A227,stroke-width:2px,color:#5C4A07
  classDef note fill:#F5F7F4,stroke:#B9D3C3,color:#55685D
  classDef dot fill:#102820,stroke:#102820,color:#102820
  class BOOT,MANUAL st
  class AUTO auto
  class FAULT fault
  class n1,n2 note
  class start dot
```

| Перехід | Умова | Дія |
|---|---|---|
| BOOT → AUTO | Налаштування з NVS валідні (або заводські при помилці CRC) | Виходи OFF до завершення ініціалізації |
| AUTO → MANUAL | Валідна команда оператора з роллю, що має дозвіл | Автоматика призупинена для механізму, ліміти діють |
| MANUAL → AUTO | Команда, 30 хв без дій або перезавантаження | Відновлення автоматики |
| AUTO/MANUAL → FAULT | 3 поспіль невдалі або недостовірні зчитування | Безпечний стан механізму, сповіщення |
| FAULT → AUTO | 3 поспіль валідні зчитування | Сповіщення закрито |

## 14. Таблиця інтерфейсів

| ID | Інтерфейс | Від → До | Протокол / формат | Примітка |
|---|---|---|---|---|
| IF-01 | Датчик повітря | SHT41 → ESP32 | I²C, 100 кГц | CRC даних SHT41 |
| IF-02 | Датчики ґрунту | Датчик → ESP32 | ADC1, 12 біт | Калібрування сухо/мокро |
| IF-03 | Виконавчі механізми | ESP32 → реле → контактори | GPIO, оптоізоляція | За замовчуванням OFF |
| IF-04 | Телеметрія і стан | ESP32 → Mosquitto | MQTT 3.1.1, JSON | QoS 0 / 1, retained state |
| IF-05 | Команди і налаштування | Backend → Mosquitto → ESP32 | MQTT, JSON | QoS 1, ack обов'язковий |
| IF-06 | Ingest | Mosquitto → Backend | MQTT | Підписка на `eden/nh/+/…` |
| IF-07 | REST API | Вебпанель → Backend | HTTP, JSON | Сесія, ролі, журнал |
| IF-08 | Оновлення в реальному часі | Backend → Вебпанель | WebSocket | Телеметрія, стан, сповіщення |
| IF-09 | Сховище | Backend → SQLite | SQL | WAL-режим, бекап щодоби |

## 15. Модель даних SQLite

```mermaid
erDiagram
  DEVICES ||--o{ MEASUREMENTS : "надсилає"
  DEVICES ||--o{ MEASUREMENTS_HOURLY : "агрегується"
  DEVICES ||--o{ ACTUATOR_EVENTS : "фіксує"
  DEVICES ||--o{ ALERTS : "генерує"
  DEVICES ||--o{ SETTINGS : "має версії"
  USERS ||--o{ COMMANDS : "ініціює"
  DEVICES ||--o{ COMMANDS : "отримує"
  USERS ||--o{ SESSIONS : "має"
  DEVICES {
    text id PK "nh-gh1-ctrl1"
    text site "nh"
    text greenhouse "gh1"
    text fw_version
    integer last_seen
  }
  MEASUREMENTS {
    integer id PK
    text device_id FK
    integer ts "UTC, с"
    real air_temp_c
    real air_rh_pct
    real soil1_pct
    real soil2_pct
    integer quality_flags
  }
  MEASUREMENTS_HOURLY {
    text device_id FK
    integer hour_ts
    real temp_avg
    real rh_avg
    real soil_avg
  }
  ACTUATOR_EVENTS {
    integer id PK
    text device_id FK
    integer ts
    text actuator "pump|fan"
    text state "ON|OFF"
    text reason "auto|manual|safety|fault"
  }
  ALERTS {
    integer id PK
    text device_id FK
    integer ts
    text type
    text severity
    integer acknowledged_by FK
  }
  SETTINGS {
    integer version PK
    text device_id FK
    text json
    integer applied_ts
  }
  COMMANDS {
    text id PK "UUID"
    integer user_id FK
    text device_id FK
    text action
    text result "accepted|rejected|timeout"
    integer ts
  }
  USERS {
    integer id PK
    text login
    text password_hash "bcrypt"
    text role "operator|admin"
  }
  SESSIONS {
    text token PK
    integer user_id FK
    integer expires_ts
  }
```

- `measurements` — сирі дані 90 днів; `measurements_hourly` — агрегати 2 роки (NFR-09).
- `commands` — журнал усіх команд із результатом ack (NFR-05).
- `settings` — версії налаштувань; поточна версія збігається з NVS контролера.
- Індекси: `(device_id, ts)` для `measurements`, `actuator_events`, `alerts`.

## 16. MQTT-топіки та формат повідомлень

Префікс: `eden/{site}/{greenhouse}/{device}` → для пілоту `eden/nh/gh1/ctrl1`.

| Топік | Напрям | QoS | Retained | Вміст |
|---|---|---|---|---|
| `…/telemetry` | контролер → сервер | 0 | ні | Вимірювання кожні 10 с |
| `…/state` | контролер → сервер | 1 | так | Режими, стан реле, версія налаштувань |
| `…/alert` | контролер → сервер | 1 | ні | Несправності, спрацювання захисту |
| `…/status` | контролер → сервер | 1 | так | `online` / `offline` (LWT) |
| `…/cmd` | сервер → контролер | 1 | ні | Команди керування й режиму |
| `…/cmd/ack` | контролер → сервер | 1 | ні | Результат виконання команди |
| `…/config/set` | сервер → контролер | 1 | ні | Нові пороги й ліміти |
| `…/config/current` | контролер → сервер | 1 | так | Застосована версія налаштувань |

```json
// …/telemetry
{"ts": 1785740400, "air": {"t": 26.4, "rh": 71.2}, "soil": [31.5, 33.0], "q": 0}

// …/cmd
{"id": "6f1c…", "action": "set_actuator", "target": "fan", "value": "ON", "ttl_s": 30, "user": "operator1"}

// …/cmd/ack
{"id": "6f1c…", "result": "rejected", "code": "SAFETY_MIN_INTERVAL", "ts": 1785740402}

// …/config/set
{"version": 7, "soil_on_pct": 30, "soil_off_pct": 36, "temp_on_c": 28.0, "hyst_c": 1.5,
 "pump_max_min": 10, "pump_pause_min": 30, "pump_max_cycles": 8, "fan_min_interval_s": 60, "fan_fault_state": "ON"}
```

Контролер відхиляє повідомлення з невідомою дією, значеннями поза діапазоном, простроченим `ttl_s` або без `id`.

## 17. Обробка помилок

| Ситуація | Виявлення | Реакція системи |
|---|---|---|
| Несправність датчика ґрунту | 3 невдалі зчитування / поза діапазоном | Полив → FAULT, насос OFF, alert |
| Несправність датчика повітря | 3 невдалі зчитування / CRC | Вентиляція → FAULT, безпечний стан (за замовчуванням ON), alert |
| Розбіжність датчиків ґрунту > 20 п.п. | Порівняння значень | Попередження, керування за нижчим значенням із лімітами |
| Втрата Wi-Fi / брокера | Помилка підключення | Автономна робота, буфер, повторне підключення з backoff |
| Зависання прошивки | Апаратний watchdog | Перезапуск ≤ 30 с, відновлення з NVS у AUTO |
| Пошкоджені налаштування в NVS | CRC / версія | Остання валідна версія або заводські значення, alert |
| Некоректна команда | Валідація API і контролера | Відхилення з кодом, запис у журнал |
| Немає ack на команду | Тайм-аут 5 с на сервері | Статус «тайм-аут» у панелі, без повтору дії автоматично |
| Втрата контролера | LWT `offline` | Сповіщення в панелі |
| Збій сервера | systemd restart | Контролер продовжує автоматику; дані — з буфера |

## 18. Безпека

- Вебпанель: вхід за логіном і паролем (bcrypt), сесії ≤ 30 хв неактивності, ролі оператор / адміністратор.
- API перевіряє роль для кожної команди; усі команди журналюються (користувач, дія, результат).
- Mosquitto: заборона анонімного доступу, окремі облікові записи для контролера й backend, ACL на топіки.
- Мережа: доступ лише з LAN клієнта або через VPN клієнта; порти сервера не публікуються в інтернет.
- Подвійна валідація команд (API + контролер) і Safety Supervisor на контролері (ADR-06).
- Апаратні засоби безпеки (аварійна кнопка, AUTO/OFF/HAND) не залежать від ПЗ.
- Обмеження пілоту: TLS для MQTT у локальній мережі не вмикається за замовчуванням — рекомендовано при масштабуванні.

## 19. Стратегія тестування

| Рівень | Що перевіряється | Інструменти / середовище | Коли |
|---|---|---|---|
| Модульні тести прошивки | Алгоритми, автомат станів, ліміти, валідація | Unity (ESP-IDF), на ПК і на ESP32 | Sprint 2–3 |
| Модульні тести backend | Валідація, правила сповіщень, авторизація | Node.js test runner | Sprint 3 |
| Інтеграційні | MQTT-контракт, ack, буфер, LWT | Стенд EDEN, тестовий брокер | Sprint 2–4 |
| Системні | FR-01…FR-12, вимірювання NFR-01…NFR-03 | Стенд, тест-план T14 | Sprint 4 |
| Надійність | 72 год без мережі, перезавантаження, несправності | Стенд, вимкнений Wi-Fi | Sprint 4 |
| Безпека | Вхід, ролі, ACL, журнал | Ручні сценарії | Sprint 4 |
| Приймальні | Критерії приймання на об'єкті | Об'єкт NovaHarvest | 30.07, 27.08 |

## 20. Матриця трасування вимог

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

Нефункціональні вимоги:

| Вимога | Реалізація | Перевірка |
|---|---|---|
| NFR-01 Період опитування датчиків | [T07 (#7)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/7) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-02 Час локальної реакції | [T11 (#11)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/11) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-03 Оновлення вебпанелі | [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13), [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18), [T22 (#22)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/22) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-04 Надійність | [T05 (#5)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/5), [T13 (#13)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/13), [T27 (#27)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/27), [T28 (#28)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/28) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-05 Безпека | [T17 (#17)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/17), [T21 (#21)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/21), [T23 (#23)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/23), [T30 (#30)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/30) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-06 Відновлення після перезавантаження | [T19 (#19)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/19), [T30 (#30)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/30) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-07 Несправність датчика | [T07 (#7)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/7), [T12 (#12)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/12) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-08 Захист обладнання | [T09 (#9)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/9), [T12 (#12)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/12) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |
| NFR-09 Масштабованість | [T03 (#3)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/3), [T18 (#18)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/18) (до 4 контролерів — перевірка T26) | [T26 (#26)](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues/26) |

## 21. Архітектурні рішення (ADR)

| ADR | Рішення | Обґрунтування |
|---|---|---|
| ADR-01 | Лише ESP32 для пілоту | Вбудований Wi-Fi, достатні ресурси для FreeRTOS і MQTT; друга MCU (STM32) не потрібна й ускладнила б систему |
| ADR-02 | Рішення керування ухвалює контролер | Автоматика працює без сервера й мережі (FR-11, NFR-02); сервер лише моніторить і передає команди |
| ADR-03 | MQTT + локальний Mosquitto | Легкий протокол для IoT, QoS, retained-стан і LWT; брокер на об'єкті не залежить від інтернету |
| ADR-04 | SQLite на локальному сервері | Один вузол, невеликий обсяг даних, проста резервна копія одним файлом |
| ADR-05 | Node.js backend | Один стек JavaScript для API, WebSocket і вебпанелі; зріла MQTT-бібліотека |
| ADR-06 | Вебпанель не має прямого доступу до обладнання | Команди: панель → API (валідація, ролі, журнал) → MQTT → контролер (повторна валідація, Safety Supervisor) |
| ADR-07 | Налаштування в NVS з версією й CRC | Відновлення після перезавантаження; некоректний запис → повернення до останньої валідної версії або заводських значень |
| ADR-08 | MANUAL — тимчасовий режим | Автоматичне повернення в AUTO через 30 хв без активності та після перезавантаження; захисні обмеження діють завжди |

## 22. Ризики та обмеження

| Ризик / обмеження | Вплив | Захід |
|---|---|---|
| Нестабільний Wi-Fi у теплиці | Затримки в панелі | Автономність, буфер, перевірка покриття на kickoff |
| Похибка ємнісних датчиків ґрунту | Хибний полив | Калібрування, 2 датчики, ліміти, FAULT |
| Перегрів шафи влітку | Збої електроніки | Шафа IP65 у тіні, вентиляційні отвори з фільтром |
| Обмежена пам'ять буфера ESP32 | Втрата даних при тривалому офлайні | 360 записів ≈ 1 год; далі — пропуск найстаріших, автоматика не зупиняється |
| Відсутність TLS у MQTT (пілот) | Ризик у мережі клієнта | Ізольована мережа/VLAN, ACL; TLS при масштабуванні |
| Одна теплиця | Масштабування не перевірене | Ідентифікатори об'єкта/теплиці в топіках і БД (NFR-09) |

---

## Додаток A. План реалізації та діаграма Ганта

| Спринт | Дати | Мета | Задач | Години |
|---|---|---|---:|---:|
| Sprint 1 | 05.07.2027 – 16.07.2027 | Вимоги, архітектура, обладнання, середовище, прототип стенду | 6 | 100 |
| Sprint 2 | 19.07.2027 – 30.07.2027 | Прошивка: датчики, реле, AUTO/MANUAL/FAULT, алгоритми, захист, MQTT-клієнт | 10 | 110 |
| Sprint 3 | 02.08.2027 – 13.08.2027 | Сервер: Mosquitto, backend, SQLite, вебпанель, автентифікація, історія й сповіщення | 8 | 128 |
| Sprint 4 | 16.08.2027 – 27.08.2027 | Інтеграція, тестування, автономність, розгортання, документація, приймання | 8 | 106 |

```mermaid
gantt
  title EDEN Smart Greenhouse — план 05.07–27.08.2027
  dateFormat YYYY-MM-DD
  axisFormat %d.%m
  excludes weekends
  section Sprint 1
  T01 Kickoff і фіналізація вимог та критері (ЯЄ) :T01, 2027-07-05, 2d
  T02 Проєктування архітектури та фіксація A (ХЛ) :T02, 2027-07-07, 3d
  T03 Специфікація MQTT-топіків і формату по (ХЛ) :T03, 2027-07-12, 3d
  T04 Підбір обладнання та специфікація (BOM (КК) :T04, 2027-07-07, 3d
  T05 Середовище розробки ESP-IDF, CI і карк (ЛА) :T05, 2027-07-07, 3d
  T06 Прототип стенду: ESP32, датчики, реле, (КК) :T06, 2027-07-12, 5d
  section Sprint 2
  T07 Драйвери датчиків повітря й ґрунту з п (ЛА) :crit, T07, 2027-07-19, 3d
  T08 Драйвер виконавчих механізмів: реле на (ЛА) :crit, T08, 2027-07-21, 2d
  T09 Силові ланцюги: реле, контактори, пере (КК) :T09, 2027-07-19, 3d
  T10 Автомат станів AUTO / MANUAL / FAULT (ЛА) :crit, T10, 2027-07-23, 4d
  T11 Локальні алгоритми поливу й вентиляції (ЛА) :crit, T11, 2027-07-26, 2d
  T12 Safety Supervisor: несправності датчик (ЛА) :crit, T12, 2027-07-27, 2d
  T13 MQTT-клієнт контролера з буфером і LWT (ЛА) :crit, T13, 2027-07-28, 2d
  T14 Тест-план і тестові сценарії системи (РД) :T14, 2027-07-19, 5d
  T15 Рев'ю прошивки та інтеграційна перевір (ХЛ) :T15, 2027-07-29, 1d
  T16 Проміжна демонстрація та приймання рез (ЯЄ) :T16, 2027-07-30, 1d
  section Sprint 3
  T17 Локальний сервер і брокер Mosquitto з  (КК) :T17, 2027-08-02, 2d
  T18 Backend Node.js і схема SQLite (РД) :crit, T18, 2027-08-03, 4d
  T19 Налаштування в NVS і відновлення після (ЛА) :crit, T19, 2027-08-02, 3d
  T20 Валідація віддалених команд і налаштув (ЛА) :crit, T20, 2027-08-04, 6d
  T21 Модель безпеки: ролі, ACL MQTT, аудит  (ХЛ) :T21, 2027-08-04, 3d
  T22 Вебпанель: поточні показники, режими,  (РД) :crit, T22, 2027-08-06, 6d
  T23 Автентифікація користувачів вебпанелі (РД) :crit, T23, 2027-08-09, 2d
  T24 Історія вимірювань і сповіщення у вебп (РД) :T24, 2027-08-11, 3d
  section Sprint 4
  T25 Наскрізна інтеграція контролера, броке (ХЛ) :T25, 2027-08-16, 3d
  T26 Системне тестування за тест-планом (РД) :crit, T26, 2027-08-18, 6d
  T27 Перевірка автономної роботи без Wi-Fi  (ЛА) :crit, T27, 2027-08-19, 2d
  T28 Виправлення дефектів прошивки за резул (ЛА) :crit, T28, 2027-08-23, 3d
  T29 Монтаж і розгортання пілотної системи  (КК) :T29, 2027-08-23, 3d
  T30 Налаштування сервера на об'єкті та пер (ХЛ) :T30, 2027-08-25, 2d
  T31 Документація: інструкції оператора й а (РД) :T31, 2027-08-24, 3d
  T32 Фінальне приймання пілотної системи (ЯЄ) :T32, 2027-08-27, 1d
  section Контрольні точки
  M1 Kickoff, старт розробки :milestone, 2027-07-05, 0d
  M2 Проміжне приймання (прошивка на ст :milestone, 2027-07-30, 0d
  M3 Серверна частина та вебпанель гото :milestone, 2027-08-13, 0d
  M4 Фінальне приймання пілотної систем :milestone, 2027-08-27, 0d
```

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

Трудовитрати за спринтами:

| Спеціаліст | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 | Разом |
|---|---:|---:|---:|---:|---:|
| Ярослав Євсєєнко | 12 | 6 | 0 | 6 | 24 |
| Хорус Луперкаль | 36 | 8 | 12 | 24 | 80 |
| Лоргар Ауреліан | 16 | 72 | 28 | 24 | 140 |
| Корвус Коракс | 36 | 12 | 12 | 20 | 80 |
| Рогал Дорн | 0 | 12 | 76 | 32 | 120 |
| **Разом** | **100** | **110** | **128** | **106** | **444** |

Development Roadmap: https://github.com/users/YaroslavYevseenko/projects/1 · репозиторій: https://github.com/YaroslavYevseenko/eden-smart-greenhouse
