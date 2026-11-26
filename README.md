# EDEN Smart Greenhouse

**Пілотна система моніторингу та автоматизації поливу й вентиляції однієї теплиці NovaHarvest.**
Розробник — EDEN Technologies (Київ, Україна). Intelligent systems. Sustainable growth.

> **Навчальна бізнес-симуляція.** EDEN Technologies і NovaHarvest — вигадані компанії; замовлення, договір і платежі імітовані.
> Репозиторій призначений для **планування майбутньої розробки**: тут зібрані вимоги, архітектура й задачі. Програмний код (прошивка, backend, вебпанель) ще не створювався — роботи заплановані на 05.07–27.08.2027.

## Посилання

| Матеріал | Адреса |
|---|---|
| Development Roadmap (GitHub Project) | https://github.com/users/YaroslavYevseenko/projects/1 — Board за статусами · Backlog за спринтами · Roadmap за датами |
| Задачі | [Issues](https://github.com/YaroslavYevseenko/eden-smart-greenhouse/issues) — 32 задачі, 444 год, 4 спринти |
| Architecture Description | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · [вебверсія](https://frolicking-pastelito-d78465.netlify.app/architecture.html) |
| Commercial Proposal CP-2027-001 | [docs/COMMERCIAL_PROPOSAL.md](docs/COMMERCIAL_PROPOSAL.md) · [вебверсія](https://frolicking-pastelito-d78465.netlify.app/proposal.html) |
| Вимоги та домовленості | [docs/CLIENT_PROJECT.md](docs/CLIENT_PROJECT.md) |
| Сайт EDEN Technologies | https://frolicking-pastelito-d78465.netlify.app |

## Система коротко

```
Датчики (SHT41, 2 × ґрунт) → ESP32 · FreeRTOS (локальна автоматика) → реле → контактори → насос / вентиляція
                                   │ Wi-Fi · MQTT
                                   ▼
             Локальний сервер: Mosquitto → Node.js backend → SQLite → Вебпанель (HTML/CSS/JS)
```

- Рішення про полив і вентиляцію ухвалює **контролер** — втрата Wi-Fi чи сервера не зупиняє автоматику.
- Налаштування зберігаються в NVS і відновлюються після перезавантаження.
- Віддалені команди валідуються двічі (backend і контролер); ручний режим не обходить захисні обмеження.
- Вебпанель не має прямого доступу до силового обладнання.

## План

| Спринт | Дати | Фокус | Задач | Години |
|---|---|---|---:|---:|
| Sprint 1 | 05.07–16.07.2027 | Вимоги, архітектура, обладнання, середовище, прототип | 6 | 100 |
| Sprint 2 | 19.07–30.07.2027 | Прошивка: датчики, реле, AUTO/MANUAL/FAULT, алгоритми, захист, MQTT | 10 | 110 |
| Sprint 3 | 02.08–13.08.2027 | Mosquitto, backend, SQLite, вебпанель, автентифікація, історія й сповіщення | 8 | 128 |
| Sprint 4 | 16.08–27.08.2027 | Інтеграція, тестування, автономність, розгортання, документація, приймання | 8 | 106 |
| **Разом** | | | **32** | **444** |

## Команда та поля задач

Співробітники EDEN не мають акаунтів GitHub у цьому репозиторії, тому задачі **не призначаються** користувачам. Відповідальний фахівець указаний у полі *Responsible Role* GitHub Project, у label `role: …` і в описі задачі.

| Фахівець | Роль | Години |
|---|---|---:|
| Ярослав Євсєєнко | CEO / Business Development Manager | 24 |
| Хорус Луперкаль | System Architect / Technical Lead | 80 |
| Лоргар Ауреліан | Embedded Software Engineer | 140 |
| Корвус Коракс | Hardware & IoT Engineer | 80 |
| Рогал Дорн | Full-stack / QA Engineer | 120 |

## Labels

`sprint: S1…S4` · `priority: high / medium` · `role: CEO · Tech Lead · Embedded · Hardware & IoT · Full-stack / QA` · `component: …` · `simulation`

---

© 2027 EDEN Technologies · навчальний проєкт · hello@eden.example.com (демонстраційна адреса)
