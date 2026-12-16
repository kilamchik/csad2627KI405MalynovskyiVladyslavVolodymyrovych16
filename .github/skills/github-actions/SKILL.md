---
name: github-actions
description: Застосовуй, коли потрібно створити або перевірити GitHub Actions workflow для збірки Rust-проєкту на Linux, Windows і macOS.
---

# GitHub Actions

Створи мінімальний GitHub Actions workflow, що запускає наявний CI-скрипт для кожної цільової ОС і завантажує зібраний artifact.

## Вхід

- Репозиторій містить `ci.sh` для Linux/macOS і `ci.bat` для Windows.
- Скрипти самі виконують збірку та тести, а також створюють каталог `dist/` із виконуваним файлом `hello`.

Перевір наявність скриптів і прочитай їх перед створенням workflow. Не створюй і не змінюй їх у межах цього skill.

## Вихід

Створи `.github/workflows/ci.yml` з такими вимогами:

- Тригери `push` і `pull_request` лише для гілок `develop` та `master`.
- Одна job зі стратегією matrix: `os: [ubuntu-latest, windows-latest, macos-latest]`, `fail-fast: false`.
- Крок checkout через `actions/checkout@v4`.
- Для не-Windows runner викликай лише `./ci.sh` з `shell: bash`.
- Для Windows runner викликай лише `ci.bat` з `shell: cmd`.
- Завантажуй `dist/` через `actions/upload-artifact@v4`, використовуючи унікальне ім'я `hello-${{ matrix.os }}` та `if-no-files-found: error`.
- У `run` кроках не викликай `cargo` або `rustc` напряму — дозволені лише запуски відповідних CI-скриптів.
- Не додавай до workflow секретів, токенів, паролів або кроків, які передають дані за межі потрібного artifact.

Приклад workflow:

```yaml
name: CI

on:
  push:
    branches: [develop, master]
  pull_request:
    branches: [develop, master]

jobs:
  build:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4

      - name: Run Unix CI script
        if: runner.os != 'Windows'
        shell: bash
        run: ./ci.sh

      - name: Run Windows CI script
        if: runner.os == 'Windows'
        shell: cmd
        run: ci.bat

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: hello-${{ matrix.os }}
          path: dist/
          if-no-files-found: error
```

## Типова помилка

**`ci.sh` не має права на виконання.** Перевір Git executable-біт. Якщо він не встановлений, познач файл виконуваним командою `git update-index --chmod=+x ci.sh` (для ще не відстежуваного файлу додай `--add`) і перевір режим повторно. Не замінюй виклик `./ci.sh` на іншу команду в workflow.

## Перевірки

1. Перевір, що `.github/workflows/ci.yml` є валідним YAML. Використовуй `actionlint`, якщо він доступний; інакше перевір синтаксис, наприклад:

   ```text
   python -c "import yaml; yaml.safe_load(open('.github/workflows/ci.yml', encoding='utf-8'))"
   ```

2. Переконайся, що в workflow є рівно три runner-и: `ubuntu-latest`, `windows-latest` і `macos-latest`.
3. Переконайся, що задані тригери `push` і `pull_request` для `develop` та `master`, а matrix має `fail-fast: false`.
4. Перевір, що Unix-крок має `shell: bash` і запускає тільки `./ci.sh`, а Windows-крок має `shell: cmd` і запускає тільки `ci.bat`.
5. Переконайся, що немає прямих викликів `cargo` чи `rustc` у командах `run`.
6. Переконайся, що artifact використовує `actions/upload-artifact@v4`, шлях `dist/`, ім'я `hello-${{ matrix.os }}` та `if-no-files-found: error`.
7. Знайди вміст файлу без урахування регістру за словами `token`, `password` і `secret`; результат пошуку має бути порожнім. Не виводь значення секретів.
8. На Linux/macOS перевір, що `ci.sh` має Git executable-біт, щоб workflow міг запустити його як `./ci.sh`.

Якщо перевірка не проходить, повідом про конкретну причину й не заявляй про успішне налаштування.

## Приклад

**Вхід**

```text
Скрипти: ci.sh, ci.bat
Гілки: develop, master
```

**Очікуваний результат**

```text
.github/workflows/ci.yml
  push і pull_request для develop та master
  matrix: ubuntu-latest, windows-latest, macos-latest
  Unix запускає ./ci.sh через bash
  Windows запускає ci.bat через cmd
  dist/ завантажується як hello-${{ matrix.os }}
```
