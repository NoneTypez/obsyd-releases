<p align="center"><b>OBSYD — releases</b></p>

<p align="center"><a href="#english">English</a> · <a href="#русский">Русский</a></p>

## English

This repository holds only the installers of **OBSYD**, a private desktop app for crypto wallets and airdrop farming. The source code is not here.

- **[Download the latest release](../../releases/latest)**: `OBSYD_<version>_aarch64.dmg` (macOS 11+, Apple silicon).
- The first install is manual: open the DMG, drag OBSYD into Applications, then **System Settings → Privacy & Security → Open Anyway** (the build is not code-signed yet).
- After that OBSYD updates itself: it checks this repository at start and every six hours, and installs a new version only when you press **Update**. Every update is signed with the OBSYD key and refused otherwise.
- `SHA256SUMS.txt` in each release lists the checksums of its files.

## Русский

Здесь лежат только установщики **OBSYD** — личного приложения для криптокошельков и фарма аирдропов. Исходного кода здесь нет.

- **[Скачать последний релиз](../../releases/latest)**: `OBSYD_<версия>_aarch64.dmg` (macOS 11+, Apple silicon).
- Первая установка вручную: откройте DMG, перетащите OBSYD в «Программы», затем **Системные настройки → Конфиденциальность и безопасность → Всё равно открыть** (сборка пока без подписи кода).
- Дальше OBSYD обновляется сам: проверяет этот репозиторий при запуске и каждые шесть часов и ставит новую версию, только когда вы нажмёте **Обновить**. Каждое обновление подписано ключом OBSYD, без подписи оно не ставится.
- `SHA256SUMS.txt` в каждом релизе — контрольные суммы его файлов.
