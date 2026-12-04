# Project Context

**Current state of the project.** Updated at the end of every session.

## 1. What this project is about

- **Name:** Flasher32G0
- **Goal:** GUI-утилита (AutoHotkey v2) для прошивки STM32 и настройки Option Bytes через STM32CubeProgrammer CLI (ST-LINK/SWD).
- **Problem it solves:** Не нужно запоминать синтаксис CLI-команд; интерфейс показывает текущие опции и позволяет записать их (BOR, IWDG, RDP, NRST MODE, BOOT0) и/или прошить flash по адресу 0x08000000.

## 2. Stack & Environment

| Component | Value |
| --- | --- |
| Language | AutoHotkey v2 |
| GUI | AutoHotkey `Gui` (Windows, адаптивный ресайз) |
| External tool | STM32CubeProgrammer CLI (`STM32_Programmer_CLI.exe`), проверенная версия 2.17.0 |
| Interface | SWD через ST-LINK; family detect по Device ID |
| Families | STM32G0 (полная), STM32G4 (полная), STM32F4 (без NRST/BOOT0), STM32F1 (только RDP) |
| OS | Windows (x86/x64) |
| Repo | `https://github.com/IgerOK/Flasher32G0` (локальный git, main) |

## 3. How to run / build / use

**Run source:**
```
git clone https://github.com/IgerOK/Flasher32G0.git
cd Flasher32G0
Flasher32G0.ahk          # нужен AutoHotkey v2
```
или запустить `Flasher32G0.exe` (компилируется вручную через Ahk2Exe).

**Build (.ahk → .exe):**
- `Ahk2Exe -in Flasher32G0.ahk -out Flasher32G0.exe` (исполняемый AHK v2)

**Memory protocol:**
1. Перед работой → читать `.project-memory/AGENTS.md`, затем `CONTEXT.md`, `TASK.md`, последние 3 записи `SESSIONS.md`.
2. По ходу — вести `.in-progress.md` (crash safety).
3. После работы — дописать `SESSIONS.md`, обновить `TASK.md`/`CONTEXT.md`/`DECISIONS.md`, закрыть `.in-progress.md`.

**Передача проекта другому агенту локально:** `.project-memory/` и `start.txt` остаются в репозитории по решению пользователя (2026-12-04) — новый агент начинает с `AGENTS.md`, как описано выше.

## 4. Current status

- **v1.1 опубликована на GitHub:** пуш `main` (до `3db5fca`), тег `v1.1`, релиз `v1.1` (id 453797442) с ассетом `Flasher32G0.exe` → https://github.com/IgerOK/Flasher32G0/releases
- **Доработка 2026-12-04 (локально, не запушена):**
  - `ReadOptionBytes`: определение G0 расширено явными DEV_ID — 0x466 (cat 1), **0x460 (cat 2: G070/G071/G081)**, **0x467 (cat 3: G0B0/G0B1/G0C1)**; раньше cat 2/3 ловились только строковым fallback «STM32G0»;
  - в лог добавляется версия STM32CubeProgrammer CLI (regex по `STM32CubeProgrammer v…`); при версии != 2.17.0 — предупреждение (парсинг вывода привязан к формату конкретной версии);
  - `.project-memory/` и `start.txt` остаются в репо (решение пользователя), строки в `.gitignore` откачены;
  - коммит сделан локально, пуш не выполнялся.
- **Доработка v1.1 (опубликовано):** BOOT0 / `nBOOT_SEL` (распознавание пина CLKSWD) для G0/G4: чекбокс лишь открывает возможность SWD/UART-прошивки, уровень пина задаёт пользователь джампером до подачи питания (детали в SESSIONS/DECISIONS). Коммиты `22ee3b2`…`a2467bf`, публикация `3db5fca`.
- `.exe` в корень репо не возвращается — раздаётся через GitHub Releases (см. DECISIONS.md).

## 5. Next steps

- Пересобрать `.exe` (Ahk2Exe) и протестировать на STM32G070:
  - семейство должно определиться как **G0** (теперь и по DEV_ID 0x460);
  - в логе должна появиться строка версии CLI (v2.17.0 — без предупреждения);
  - BOOT0-путь: чекбокс ВКЛ + CLKSWD=1 (джампер к VCC) → прошивка по UART; снять джампер + RESET → user flash.
- Проверить запуск правок 2026-12-04 на Windows (AHK v2 синтаксис здесь не проверялся).
- Пуш на GitHub — только по явному запросу пользователя (не пушить без подтверждения); затем тег/релиз v1.1.1 или v1.2.

## 6. Session bookkeeping

- **Last session focus:** 2026-12-04 — ревью проекта, явные DEV_ID G0 cat 2/3, контроль версии CLI в логе; заметки и start.txt сохранены в репо.
- **Next logical step:** пересборка .exe и тест на STM32G070, потом пуш по запросу.
