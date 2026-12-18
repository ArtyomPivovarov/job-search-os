# Job Search OS

[English version](README.md)

Инструменты, которые дают человеку преимущество в поиске работы. Ваши данные живут в вашем Google Drive, в одной папке «Job Search OS» (таблица-трекер, четыре документа базы знаний, версии CV, резервные копии). Продукты работают с этими данными и сами ничего личного не хранят.

## Продукты

| Продукт | Что это | Статус |
|---|---|---|
| [Навыки](products/skills/README.ru.md) | Плагин для Claude: проверяет ответы в Gmail, hh.ru, YC, LinkedIn и Telegram Web, готовит ответы и follow-up, назначает звонки, ищет вакансии и откликается с вашего «ок», ведёт один список задач. Режимы DRY → DRAFTS → AUTOPILOT, по умолчанию DRY | 0.3.1, только Claude. Каждый канал в статусе draft, пока не пройдены его сценарии |

Установка в Claude Code:
```bash
claude plugin marketplace add ArtyomPivovarov/job-search-os
```
```bash
claude plugin install job-search-os@job-search-os
```
Подробности, обновление и путь через claude.ai: [products/skills/README.ru.md](products/skills/README.ru.md).

## Репозиторий

```
.claude-plugin/marketplace.json   маркетплейс Claude → products/skills
products/skills/                  плагин: skills/, evals/, README, TESTING, CHANGELOG, KNOWN_LIMITATIONS
docs/                             ROADMAP, DECISIONS, PRIVACY_AND_SAFETY
scripts/                          validate, pii-scan, package
tests/scenarios/                  поведенческие сценарии на живых тестовых аккаунтах
```

## Разработка

```bash
git config core.hooksPath .githooks
```
```bash
scripts/validate && scripts/pii-scan
```
```bash
scripts/package
```
Правила для участников и агентов: [CLAUDE.md](CLAUDE.md). Как проверить: [products/skills/TESTING.ru.md](products/skills/TESTING.ru.md). Приватность: [docs/PRIVACY_AND_SAFETY.ru.md](docs/PRIVACY_AND_SAFETY.ru.md).

## Лицензия

[MIT](LICENSE)
