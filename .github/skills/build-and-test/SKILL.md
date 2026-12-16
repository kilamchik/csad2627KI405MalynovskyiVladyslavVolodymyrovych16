---
name: build-and-test
description: Застосовуй, коли для наявних src/lib.rs і src/main.rs потрібно налаштувати Cargo, тест basic_addition, CI-скрипти та перевірити збірку.
---

# Build and Test

Налаштуй Cargo-проєкт, тестування та скрипти збірки для Linux, macOS і Windows.

## Вхід

- Наявні `src/lib.rs` і `src/main.rs`.
- Бібліотека надає `hello_lib::add(a, b)`.
- Назва проєкту — `hello`.

Перед початком перевір наявність і вміст вхідних файлів. Якщо `src/lib.rs` або `src/main.rs` відсутній, повідом про це та зупинись; не створюй і не змінюй ці файли в межах цього skill.

## Вихід

Створи або налаштуй такі файли:

### `Cargo.toml`

Задай такі секції та значення:

```toml
[package]
name = "hello"
version = "0.1.0"
edition = "2021"

[lib]
name = "hello_lib"
path = "src/lib.rs"

[[bin]]
name = "hello"
path = "src/main.rs"
```

Якщо `Cargo.toml` уже існує, перевір його структуру і внеси необхідні значення в наявні секції. Не додавай дублікати `[package]`, `[lib]` або `[[bin]]`; збережи не пов'язані з цією конфігурацією секції.

### `tests/test_basic.rs`

Додай інтеграційний тест:

```rust
#[test]
fn basic_addition() {
    assert_eq!(hello_lib::add(2, 3), 5);
}
```

### `Cargo.lock`

Згенеруй або онови файл командою `cargo build`. Не створюй і не редагуй його вручну.

### `ci.sh`

Створи Bash-скрипт для Linux і macOS, який завершується з помилкою, якщо будь-яка команда не вдалася:

```bash
#!/usr/bin/env bash
set -euo pipefail

cargo build --release
cargo test --release
mkdir -p dist
cp target/release/hello dist/hello
```

Зроби `ci.sh` виконуваним у Git командою `git update-index --add --chmod=+x ci.sh`. Прапорець `--add` потрібний, якщо новий скрипт ще не має запису в Git index. Переконайся, що скрипт запускається як виконуваний файл.

### `ci.bat`

Створи Windows-скрипт, який після кожної команди перевіряє `%errorlevel%` і завершується з ненульовим кодом при помилці. Порядок команд: release-збірка, release-тести, створення `dist/` за потреби, копіювання `target\release\hello.exe` у `dist\hello.exe`.

```bat
@echo off
cargo build --release
if errorlevel 1 exit /b %errorlevel%
cargo test --release
if errorlevel 1 exit /b %errorlevel%
if not exist "dist" mkdir "dist"
if errorlevel 1 exit /b %errorlevel%
copy /Y "target\release\hello.exe" "dist\hello.exe"
if errorlevel 1 exit /b %errorlevel%
```

Каталог `dist/` має бути створений до копіювання. Не видаляй і не очищай його вміст.

## Ідемпотентність і робота з файлами

- Перевір наявні файли перед зміною та збережи не пов'язаний із цим завданням вміст.
- У `Cargo.toml` оновлюй відповідні наявні секції замість додавання дублікатів.
- Не змінюй правильні файли без потреби. `Cargo.lock` підтримуй через Cargo, не вручну.
- Повторний запуск не повинен дублювати секції чи тестові функції.
- Якщо наявний файл конфліктує з потрібною конфігурацією і безпечне точкове оновлення неможливе, повідом шлях і причину та зупинись.

## Перевірки

1. Переконайся, що команда `cargo` доступна. Якщо її не знайдено, повідом, що потрібен Rust toolchain, який встановлюється через `rustup`, і зупинись. Не заявляй про успішну збірку чи тести.
2. Виконай `cargo build`, щоб створити або оновити `Cargo.lock`.
3. Виконай `cargo test` і перевір, що вивід містить `test basic_addition ... ok`.
4. Запусти відповідний платформі скрипт `ci.sh` або `ci.bat` та перевір код завершення.
5. Переконайся, що створено виконуваний release-файл і його копію в `dist/`: на Linux/macOS — `target/release/hello` та `dist/hello`; на Windows — `target\release\hello.exe` та `dist\hello.exe`.
6. На Linux/macOS перевір, що `ci.sh` має executable-біт. Якщо копіювання не вдалося через відсутній `dist/`, створи каталог перед копіюванням і повтори перевірку.

## Типові помилки

- **`cargo` не знайдено.** Повідом, що потрібен Rust toolchain, встановлений через `rustup`; зупинись і не оголошуй перевірки успішними.
- **На Windows виконуваний файл має розширення `.exe`.** Використовуй `target\release\hello.exe` і копіюй його як `dist\hello.exe`.
- **`dist/` не існує перед копіюванням.** Створи каталог (`mkdir -p dist` у Bash або `if not exist "dist" mkdir "dist"` у Batch) перед командою копіювання.

## Приклад

**Вхід**

```text
Наявні файли: src/lib.rs, src/main.rs
```

**Очікуваний результат**

```text
Cargo.toml
Cargo.lock                 # згенерований cargo build
tests/test_basic.rs        # basic_addition проходить
ci.sh                      # Bash, set -euo pipefail, executable-біт
ci.bat                     # перевіряє помилки після кожної команди
dist/hello                 # після ci.sh на Linux/macOS
dist/hello.exe             # після ci.bat на Windows
```

Успішний запуск `cargo test` містить:

```text
test basic_addition ... ok
```
