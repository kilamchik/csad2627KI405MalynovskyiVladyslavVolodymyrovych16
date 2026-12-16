# csad2627KI405MalynovskyiVladyslavVolodymyrovych16

**ПІП:** Малиновський Владислав Володимирович

**Група:** КІ-405

**Варіант:** 16 (Rust, Cargo, `cargo test`)

## Опис проєкту

Проєкт містить інструкції для AI-агента у VS Code Copilot, який створює базовий кросплатформний Rust-проєкт із Cargo, тестами та CI для Windows, Linux і macOS.

## Запуск проєкту

```sh
cargo run --release
```

Зібраний виконуваний файл:

- Linux/macOS: `./target/release/hello`
- Windows: `target\release\hello.exe`

## Запуск агента

1. Відкрийте папку репозиторію у VS Code.
2. Відкрийте Copilot Chat.
3. Виберіть агента `build-engineer`.
4. Виконайте команду `/init`.

## Commands

- `/git-init` — перевірити Git-репозиторій і налаштувати `.gitignore`.
- `/create-project` — створити scaffold Rust-проєкту.
- `/create-build` — налаштувати Cargo, тест і CI-скрипти.
- `/create-actions` — створити GitHub Actions workflow.
- `/check` — перевірити структуру, збірку, тести та CI без змін файлів проєкту.
- `/init` — послідовно виконати початкове налаштування та перевірки.
