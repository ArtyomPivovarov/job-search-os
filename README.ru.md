# Job Search OS

[English version](README.md)

Инструменты, которые дают человеку преимущество в поиске работы. Ваши данные живут в вашем Google Drive, в одной папке «Job Search OS» (таблица-трекер, четыре документа базы знаний, версии CV, резервные копии). Продукты работают с этими данными и сами ничего личного не хранят.

## Продукты

| Продукт | Что это | Статус |
|---|---|---|
| [Скиллы](products/skills/README.ru.md) | Навыки для ИИ-агента: разбирают почту по поиску работы, следят за ответами во всех каналах, готовят ответы и напоминания, ищут вакансии и откликаются, ведут один список задач. Режимы DRY → DRAFTS → AUTOPILOT, по умолчанию DRY | 0.2.0. Claude: поддерживается. ChatGPT / Codex, Gemini CLI, другие клиенты Agent Skills: черновик |

Установка в Claude Code:
```
/plugin marketplace add ArtyomPivovarov/job-search-os
/plugin install job-search-os@job-search-os
```
Другие платформы: [products/skills/README.ru.md](products/skills/README.ru.md).

## Репозиторий

```
.claude-plugin/marketplace.json   каталог Claude → products/skills
.agents/plugins/marketplace.json  каталог Codex → products/skills
products/skills/                  набор скиллов: skills/, манифесты платформ, README, CHANGELOG
docs/                             PLATFORMS, ROADMAP, DECISIONS, PRIVACY_AND_SAFETY
scripts/                          validate, check-neutral, pii-scan, package
tests/scenarios/                  поведенческие сценарии (формат в README)
```

## Разработка

```bash
git config core.hooksPath .githooks
```
```bash
scripts/validate && scripts/check-neutral && scripts/pii-scan
```
```bash
scripts/package
```
Правила для участников и агентов: [CLAUDE.md](CLAUDE.md). Поддержка платформ и источники: [docs/PLATFORMS.md](docs/PLATFORMS.md). Приватность: [docs/PRIVACY_AND_SAFETY.ru.md](docs/PRIVACY_AND_SAFETY.ru.md).

## Лицензия

[MIT](LICENSE)
