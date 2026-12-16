<div align="center">

# Awesome AI Skills

**Курируемая коллекция Agent Skills и полезных companion tools для Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor и других AI-агентов.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

Каталог практических skills и инструментов для разработки, тестирования, дизайна, исследований и других задач.

> Новичкам: [что такое Agent Skills, как их устанавливать и создавать](docs/guide.md).
>
> **Последняя проверка списка:** 31 июля 2026 года. Популярность учитывается, но не является единственным критерием: также важны практическая польза, документация, лицензия и активность проекта.

## Каталог

* [Стандарт и официальные коллекции](#стандарт-и-официальные-коллекции)
* [Установка, управление и инструменты](#установка-управление-и-инструменты)
* [Разработка и инженерные процессы](#разработка-и-инженерные-процессы)
* [C# и .NET](#c-и-net)
* [Базы данных и SQL](#базы-данных-и-sql)
* [JavaScript и тестирование](#javascript-и-тестирование)
* [Дизайн и интерфейсы](#дизайн-и-интерфейсы)
* [Исследования, знания и продуктивность](#исследования-знания-и-продуктивность)
* [Маркетинг и большие коллекции](#маркетинг-и-большие-коллекции)

### Стандарт и официальные коллекции

* [agentskills/agentskills](https://github.com/agentskills/agentskills) - открытая спецификация Agent Skills, документация и правила совместимости.
* [anthropics/skills](https://github.com/anthropics/skills) - официальные примеры Anthropic: документы, таблицы, PDF, презентации, дизайн и технические workflows.
* [openai/plugins](https://github.com/openai/plugins) - актуальная коллекция плагинов Codex со skills, MCP, agents, commands и другими расширениями.
* [google/skills](https://github.com/google/skills) - официальные skills для Google Cloud, Gemini API, Firebase, BigQuery, Cloud Run, GKE и архитектурных практик.
* [microsoft/skills](https://github.com/microsoft/skills) - skills, custom agents и MCP-конфигурации для Azure SDK, Microsoft Foundry и облачной разработки.
* [huggingface/skills](https://github.com/huggingface/skills) - работа с Hugging Face Hub, датасетами, моделями, обучением, оценкой и публикацией ML-артефактов.

### Установка, управление и инструменты

* [vercel-labs/skills](https://github.com/vercel-labs/skills) - универсальный `npx skills`: установка, обновление и запуск skills в Claude Code, Codex, Cursor, Gemini CLI и десятках других агентов.
* [numman-ali/openskills](https://github.com/numman-ali/openskills) - универсальный загрузчик `SKILL.md`, включая агентов без нативной поддержки skills через интеграцию с `AGENTS.md`.
* [rtk-ai/rtk](https://github.com/rtk-ai/rtk) - CLI proxy для Claude Code, Codex и других AI-агентов, который фильтрует и сжимает вывод shell-команд (`git`, тесты, линтеры и другие) до попадания в контекст модели, сокращая расход токенов.

### Разработка и инженерные процессы

* [obra/superpowers](https://github.com/obra/superpowers) - полная инженерная методология: discovery, планирование, TDD, системная отладка, code review, worktrees и multi-agent разработка.
* [mattpocock/skills](https://github.com/mattpocock/skills) - небольшие компонуемые skills для реальной разработки: уточнение требований, спецификации, TDD, диагностика, архитектура и ревью.
* [openai/plugins: security-scan](https://github.com/openai/plugins/tree/main/plugins/codex-security/skills/security-scan) - проводит последовательный security-аудит репозитория или выбранной директории: строит threat model, ищет и проверяет уязвимости, анализирует attack paths и формирует отчет.
* [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) - маршрутизирует авторизованные задачи reverse engineering и security-анализа по специализированным skills для APK, бинарных файлов, JavaScript, malware, firmware и CTF с обязательной фиксацией scope и доказательств.
* [openai/plugins: gh-fix-ci](https://github.com/openai/plugins/tree/main/plugins/github/skills/gh-fix-ci) - диагностирует падающие проверки GitHub Actions в Pull Request через GitHub-контекст и `gh`, объясняет причину и готовит план исправления перед внесением изменений.
* [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) - официальные frontend-skills Vercel: React, Next.js, web design, деплой, производительность и оптимизация проектов.
* [antfu/skills](https://github.com/antfu/skills) - практики Anthony Fu и синхронизируемые skills для Vue, Nuxt, Vite, Vitest, VueUse и современного TypeScript-стека.
* [remotion-dev/skills](https://github.com/remotion-dev/skills) - создание программного видео с Remotion и React по рекомендациям команды Remotion.
* [muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) - context engineering, память, tool design, evaluation, multi-agent архитектуры и production agent systems.
* [yylo-dev/yylo-skills](https://github.com/yylo-dev/yylo-skills) - коллекция skills для инженерного workflow coding-агентов: Kanban-доска, ledger задач с зависимостями, планирование, изучение архитектуры проекта, wiki и проверяемые артефакты.

### C# и .NET

* [dotnet/skills](https://github.com/dotnet/skills) - официальная коллекция команды .NET для C#, ASP.NET Core, Entity Framework Core, тестирования, диагностики производительности и сборки; в том числе `optimizing-ef-core-queries`, `run-tests`, `analyzing-dotnet-performance`, `test-anti-patterns`, `dotnet-webapi`, `code-testing-agent` и `csharp-scripts`.
* [wshaddix/dotnet-skills](https://github.com/wshaddix/dotnet-skills) - навыки и специализированные агенты для современного C#, SOLID, асинхронного кода, DI, EF Core, безопасности и архитектуры .NET-приложений.
* [managedcode/dotnet-skills](https://github.com/managedcode/dotnet-skills) - каталог .NET skills с CLI для установки, обновления и подбора навыков по зависимостям и структуре проекта.

### Базы данных и SQL

* [supabase/agent-skills: supabase-postgres-best-practices](https://github.com/supabase/agent-skills/tree/main/skills/supabase-postgres-best-practices) - рекомендации по производительности PostgreSQL, индексам, пулам соединений, блокировкам, проектированию схем и Row-Level Security.
* [wshobson/agents: postgresql-table-design](https://github.com/wshobson/agents/tree/main/plugins/database-design/skills/postgresql-table-design) - проектирование таблиц PostgreSQL с корректными типами данных, ограничениями, ключами и индексами.
* [wshobson/agents: sql-optimization-patterns](https://github.com/wshobson/agents/tree/main/plugins/developer-essentials/skills/sql-optimization-patterns) - оптимизация SQL-запросов через анализ планов выполнения, JOIN, индексов и проблем N+1.
* [wshobson/agents: database-migration](https://github.com/wshobson/agents/tree/main/plugins/framework-migration/skills/database-migration) - планирование безопасных миграций схемы, совместимости версий, откатов и изменений без простоя.
* [github/awesome-copilot: postgresql-code-review](https://github.com/github/awesome-copilot/tree/main/skills/postgresql-code-review) - ревью PostgreSQL-запросов и схем с учетом производительности, безопасности и специфики СУБД.
* [github/awesome-copilot: sql-code-review](https://github.com/github/awesome-copilot/tree/main/skills/sql-code-review) - универсальный code review SQL на ошибки корректности, сопровождения, безопасности и производительности.
* [microsoft/postgres-skills](https://github.com/microsoft/postgres-skills) - навыки PostgreSQL и MCP-инструменты для анализа планов запросов, индексов, диагностики и эксплуатации баз данных.
* [microsoft/microsoft-sql](https://github.com/microsoft/microsoft-sql) - специализированные skills для SQL Server и Azure SQL: T-SQL, execution plans, блокировки, безопасность, миграции и EF Core.

### JavaScript и тестирование

* [LambdaTest/agent-skills: karma-skill](https://github.com/LambdaTest/agent-skills/tree/main/karma-skill) - настраивает Karma для браузерных JavaScript/TypeScript-тестов: frameworks, browsers, coverage, reporters и запуск в CI.
* [LambdaTest/agent-skills: jasmine-skill](https://github.com/LambdaTest/agent-skills/tree/main/jasmine-skill) - помогает писать Jasmine-тесты со spies, matchers и асинхронными сценариями. Хорошее дополнение к Karma-проектам.
* [obra/superpowers: systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) - ведет от воспроизведения ошибки и сбора фактов к поиску первопричины, проверке гипотез и минимальному исправлению.
* [obra/superpowers: verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) - требует запускать актуальные проверки и читать их результат перед утверждением, что задача завершена или исправление работает.
* [obra/superpowers: requesting-code-review](https://github.com/obra/superpowers/tree/main/skills/requesting-code-review) - формирует контекст для отдельного code-review перед завершением крупной задачи или merge.
* [obra/superpowers: test-driven-development](https://github.com/obra/superpowers/tree/main/skills/test-driven-development) - задает строгий цикл RED-GREEN-REFACTOR: сначала падающий тест, затем минимальная реализация и рефакторинг.
* [LambdaTest/agent-skills: cicd-pipeline-skill](https://github.com/LambdaTest/agent-skills/tree/main/cicd-pipeline-skill) - генерирует CI/CD-конфигурации для автоматизированных тестов в GitHub Actions, GitLab CI, Jenkins и Azure DevOps.

Для проекта на Karma и Jasmine базовый набор: `karma-skill`, `jasmine-skill`, `systematic-debugging` и `verification-before-completion`. TDD, code review и CI/CD skills можно подключать по процессам команды.

### Дизайн и интерфейсы

* [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - генерация дизайн-систем, UI/UX-рекомендации, типографика, цвета, компоненты и интерфейсы для разных платформ.
* [anthropics/skills: frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) - официальный skill Anthropic для создания выразительных production-grade интерфейсов с продуманными композицией, типографикой, цветом, визуальной иерархией и motion.
* [emilkowalski/skills](https://github.com/emilkowalski/skills) - коллекция skills для создания и ревью UI-анимаций, оптимизации их производительности и улучшения дизайна и поведения интерфейсов.
* [vercel-labs/agent-skills: web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) - аудит web-интерфейсов по рекомендациям Vercel: accessibility, UX, формы, typography, motion и другие детали реализации UI.
* [mikezupper/modern-css-skill](https://github.com/mikezupper/modern-css-skill) - современный platform-native CSS с упором на container queries, Grid/Subgrid, cascade layers, `:has()`, popover, anchor positioning, responsive и accessibility без лишних JavaScript-хаков.
* [openai/skills: figma](https://github.com/openai/skills/tree/main/skills/.curated/figma) - официальный skill OpenAI для работы через Figma MCP: получает design context, screenshots, variables и assets из Figma и помогает переводить Figma nodes в production code.
* [openai/skills: figma-implement-design](https://github.com/openai/skills/tree/main/skills/.curated/figma-implement-design) - переносит дизайн из Figma в production-ready код с 1:1 visual fidelity, использованием design tokens и обязательной проверкой результата относительно исходного макета.

### Исследования, знания и продуктивность

* [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) - исследование свежей информации из Reddit, Hacker News, YouTube, X и других источников с итоговым синтезом.
* [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) - превращает книги и наборы документов PDF, EPUB, DOCX, Markdown и других форматов в структурированные Agent Skills с главами, глоссарием, паттернами и шпаргалкой для загрузки знаний по запросу.
* [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills) - Obsidian Markdown, Bases, JSON Canvas, CLI и работа с базой знаний.
* [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) - более короткие и action-first ответы: следующий шаг сначала, нумерованные действия и минимум отвлечений.
* [Nanako0129/sepia](https://github.com/Nanako0129/sepia) - помогает писать, диагностировать и перерабатывать художественные и профессиональные тексты, уменьшая типичные признаки AI-generated prose; поддерживает отдельные workflows для release notes, PR и issue replies, postmortems, tickets и технических статей.
* [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com) - 5 Agent Skills (`SKILL.md`) для медицинского Q&A, разбора лабораторных анализов (HbA1c, CKD-EPI 2021 eGFR, FIB-4, липиды, единицы СИ), планирования питания по критериям ВОЗ для АТР и навигации по справочнику здоровья на 15 языках (включая `locales/ru`) с zero-auth Remote MCP-сервером (`https://healthvietnam.com/mcp`, `CC BY 4.0`, не для диагностики).

### Маркетинг и большие коллекции

* [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) - copywriting, SEO, CRO, аналитика, customer research, email, paid ads и другие маркетинговые workflows.
* [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) - большая мультидоменная библиотека: engineering, product, marketing, finance, compliance, research и business operations.

## Участие

Pull Requests приветствуются. Требования и формат записи находятся в [CONTRIBUTING.md](CONTRIBUTING.md).

Перед установкой сторонних skills и инструментов прочитайте раздел [Безопасность](docs/guide.md#безопасность).
