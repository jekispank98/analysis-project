# analysis-project

Небольшой учебный проект на Rust: парсер строк логов + простой CLI для чтения файла и печати распарсенных событий.

## Что внутри

- Библиотека `analysis`:
  - `analysis::read_log(reader, mode, request_ids)` читает поток строк и возвращает `Vec<LogLine>`.
  - `analysis::ReadMode` включает фильтры: `All`, `Errors`, `Exchanges`.
  - Парсер и модели данных лежат в `src/parse.rs`.
- Бинарник `cli` (`src/main.rs`) открывает файл логов, парсит и печатает результат.

## Быстрый старт

```bash
cargo test
cargo run -- example.log
```

Если по привычке передан аргумент с префиксом `--`, тоже сработает:

```bash
cargo run -- --example.log
```

## Формат логов (пример)

В репозитории есть пример `example.log`. Строки выглядят примерно так:

- `System::Error ... requestid=...`
- `System::Trace ... requestid=...`
- `App::Error ... requestid=...`
- `App::Trace ... requestid=...`
- `App::Journal ... requestid=...`

## Использование как библиотеки

```rust
use analysis::{read_log, ReadMode};

let logs = read_log("System::Error NetworkError \"url\" requestid=1\n".as_bytes(), ReadMode::All, &[]);
assert_eq!(logs.len(), 1);
```

## Требования

- Rust toolchain с edition 2024 (см. `Cargo.toml`).

