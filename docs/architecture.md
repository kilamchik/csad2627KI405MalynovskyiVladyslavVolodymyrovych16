# Архітектура агента

## 1. Які проблеми вирішує агент

Агент автоматизує початкове налаштування кросплатформного Rust-проєкту: створює базову структуру Cargo, додає тест для функції додавання та налаштовує скрипти збірки і GitHub Actions для Linux, Windows і macOS. Він також перевіряє очікувану структуру та результат збірки, дотримуючись правил безпечної та ідемпотентної роботи з файлами.

## 2. Skills та їхні обов'язки

- **`project-scaffold`** (`.github/skills/project-scaffold/SKILL.md`) — створює структуру Rust-проєкту: бібліотеку з `add`, виконуваний Hello World, порожні каталоги `tests/` і `docs/`, а також README, якщо його ще немає.
- **`build-and-test`** (`.github/skills/build-and-test/SKILL.md`) — налаштовує `Cargo.toml`, інтеграційний тест `basic_addition`, генерує `Cargo.lock` через Cargo та створює кросплатформні `ci.sh` і `ci.bat`.
- **`github-actions`** (`.github/skills/github-actions/SKILL.md`) — налаштовує workflow для `push` і `pull_request` на `develop` та `master`, запускає CI-скрипти на трьох ОС і завантажує артефакт із `dist/`.

## 3. Доступні користувачу commands

- `/git-init` — перевіряє або ініціалізує Git-репозиторій і налаштовує `.gitignore`.
- `/create-project` — виконує skill `project-scaffold` для створення Rust scaffold.
- `/create-build` — виконує skill `build-and-test` для Cargo, тестів і CI-скриптів.
- `/create-actions` — виконує skill `github-actions` для GitHub Actions workflow.
- `/check` — у режимі лише для читання перевіряє структуру, збірку, тести, виконуваний файл, workflow і правила `.gitignore`.
- `/init` — послідовно запускає команди налаштування, а потім `/check`.

## 4. Дані між етапами

1. **`project_name` → `src/`:** `/create-project` передає до `project-scaffold` параметри `language=Rust` і `project_name=hello`. Skill створює `src/lib.rs` із `add` та `src/main.rs`, який використовує `hello_lib::add` і друкує привітання.
2. **`src/` → `Cargo.toml`:** `/create-build` передає шляхи до наявних вихідних файлів у `build-and-test`. Manifest оголошує пакет `hello`, бібліотечний crate `hello_lib` із `src/lib.rs` та виконуваний файл `hello` із `src/main.rs`.
3. **`Cargo.toml` → `ci.sh` / `ci.bat`:** CI-скрипти виконують release-збірку та тести, а потім копіюють виконуваний файл до `dist/`. Bash-скрипт використовує `target/release/hello`; Windows Batch-скрипт — `target\release\hello.exe`.
4. **`ci.sh` / `ci.bat` → `ci.yml`:** skill `github-actions` налаштовує matrix для Ubuntu, Windows і macOS. Workflow викликає відповідний скрипт, не запускаючи `cargo` чи `rustc` безпосередньо, і завантажує вміст `dist/` як artifact.

## 5. Обробка помилок в оркестраторі `init`

`/init` читає та виконує prompt-файли строго в послідовності: `git-init`, `create-project`, `create-build`, `create-actions`, `check`. Після кожного кроку він перевіряє результат і переходить далі лише після успіху. Якщо крок або його post-check завершується помилкою, оркестратор зупиняється, не запускає наступні кроки, повідомляє назву кроку, причину та що потрібно виправити. Решта кроків позначається `NOT RUN`. Загальний успіх дозволений лише тоді, коли `/check` завершився зі статусом `PASSED`.

## 6. Відповідність файлів ролям

| Роль | Розташування | Призначення |
|---|---|---|
| Agent | `.github/agents/` | Визначення ролі, відповідальності, доступних skills і правил агента. |
| Skills | `.github/skills/` | Повторно використовувані спеціалізовані інструкції для scaffold, збірки й тестування та GitHub Actions. |
| Commands | `.github/prompts/` | Prompt-файли команд, доступних користувачу, включно з оркестратором `init` і перевіркою `check`. |

## 7. Формат VS Code Copilot

Структуру інструкцій побудовано з використанням форматів VS Code Copilot: **custom agents**, **prompt files** і **agent skills**. Агент поєднує загальні правила роботи, prompt-файли задають користувацькі команди, а skills містять спеціалізовані процедури для окремих етапів.
