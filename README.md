# Быстрые фразы (Vosk)

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Rust · v1.0.1

«Джарвис, включи пылесос» — сценарий Home Assistant запускается сразу. Фразы слушает Vosk у вас дома.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-vosk?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-vosk/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-vosk/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-vosk/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Мгновенный запуск сценариев Home Assistant по фразе после «Джарвис», без ожидания ИИ.
- Фразы — из автоматизаций HA с триггером «Предложение».
- Сервер Vosk находится автоматически, адрес можно указать вручную.
- Распознавание у вас дома: звук не уходит в интернет.

## Примеры

| Скажите | Что будет |
|---|---|
| «Джарвис, включи пылесос» | Сценарий запущен |
| «Джарвис, спокойной ночи» | Свет выключен |
| «Джарвис, я дома» | Сцена включена |

## Установка

1. Откройте панель колонки с YaJarvis 0.10.29 или новее.
2. **Плагины → Каталог → Быстрые фразы (Vosk) → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-vosk/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| Адрес Vosk-сервера | Пусто — Джарвис сам найдёт сервер в домашней сети. Иначе ws://адрес:2700 | — |

## Доступ

- Отдельный процесс, общается с ядром по JSON-RPC через stdin/stdout.

## Как устроен

```
plugin.json      манифест: id, версия, права
lib/             логика плагина (библиотека)
plugin/src/      процесс плагина: JSON-RPC с ядром
build.sh         сборка arm64 и armv7
.github/         тесты, сборка и релиз по тегу
```

## Разработка

```sh
cargo test --locked --workspace   # тесты
sh build.sh                       # dist/jarvis-plugin-arm64.zip и jarvis-plugin-armv7.zip
PLUGIN_ARCHES=android-arm64 sh build.sh   # dist/jarvis-plugin-android-arm64.zip (Android, нужен ANDROID_NDK_HOME)
```

Для `build.sh` нужны Rust, [zig](https://ziglang.org) и `cargo-zigbuild`.

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
