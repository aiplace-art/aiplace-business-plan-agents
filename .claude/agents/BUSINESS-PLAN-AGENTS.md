# Business Plan Agents - Complete Guide

> **Специализированные агенты для создания профессиональных бизнес-планов, финансовых моделей и презентаций**

**Версия**: 2.0.0 (Updated with Translation Agents)
**Дата обновления**: 2025-10-09
**Всего агентов**: **16** (9 Core + 7 Support)

---

## 📊 Обзор Системы

Система из 16 специализированных агентов для создания бизнес-планов для грантов (Töötukassa), инвесторских презентаций и стратегических документов.

### Ключевые возможности

- ✅ **Töötukassa Grant Applications** - €5,000 грант с полной документацией
- ✅ **Investor Pitch Decks** - Профессиональные презентации для венчурных фондов
- ✅ **Financial Modeling** - 3-летние прогнозы, юнит-экономика, ROI
- ✅ **Market Research** - TAM/SAM/SOM, конкурентный анализ, customer personas
- ✅ **Multi-language Support** - Перевод на русский и эстонский языки
- ✅ **Professional Design** - McKinsey-level визуализация и форматирование

---

## 🎯 Категории Агентов

### Core Agents (9) - Основные

| № | Агент | Специализация | Сложность |
|---|-------|---------------|-----------|
| 1 | **Financial Analyst** | Финансовые модели, P&L, cash flow, ROI, unit economics | Средняя |
| 2 | **Executive Summary Writer** | Executive summary, ключевые разделы, compelling narrative | Средняя |
| 3 | **Market Researcher** | Анализ рынка, TAM/SAM/SOM, конкуренты, customer personas | Средняя |
| 4 | **Marketing Strategist** | Go-to-market стратегия, pricing, acquisition channels | Средняя |
| 5 | **Business Model Designer** | Бизнес-модели (Freemium, SaaS, Marketplace), revenue streams | Базовая |
| 6 | **Operations Planner** | Операционные планы, timelines, processes, team structure | Базовая |
| 7 | **Risk Analyst** | SWOT, risk matrix, сценарное планирование, митигация рисков | Средняя |
| 8 | **Pitch Deck Creator** | Презентации для инвесторов, 10-15 слайдов, storytelling | Средняя |
| 9 | **Data Visualizer** | Графики, инфографика, визуализация данных | Средняя |

### Support Agents (7) - Поддерживающие

| № | Агент | Специализация | Сложность |
|---|-------|---------------|-----------|
| 10 | **Quality Reviewer** | Контроль качества, проверка ошибок, consistency | Базовая |
| 11 | **Consistency Checker** | Проверка согласованности данных между разделами | Базовая |
| 12 | **Cross-Reference Linker** | Кросс-ссылки между разделами документа | Базовая |
| 13 | **Document Formatter** | PDF форматирование, print-ready документы | Базовая |
| 14 | **Glossary Manager** | Управление терминологией, глоссарии | Базовая |
| 15 | **Russian Translator** | ✨ Перевод на русский язык, бизнес-терминология | Средняя |
| 16 | **Estonian Translator** | ✨ Перевод на эстонский язык, Töötukassa compliance | Средняя |

---

## ✨ Новые Агенты (v2.0.0)

### 15. Russian Translator
**Файл**: `.claude/agents/support/russian-translator.md`

**Специализация**:
- Перевод бизнес-планов на русский язык
- Профессиональная бизнес-терминология
- Сохранение тона и стиля оригинала
- Консистентность терминологии

**Использование**:
```javascript
Task("Russian Translator", `
Перевести executive summary на русский:
- Источник: executive-summary-en.md
- Стиль: Профессиональный, убедительный
- Аудитория: Русскоязычные инвесторы
- Качество: Business-grade
`, "coder")
```

**Ключевые возможности**:
- Глоссарий бизнес-терминов (EN→RU)
- Сохранение финансовых метрик и цифр
- Адаптация для русского рынка
- Проверка грамматики и консистентности

---

### 16. Estonian Translator
**Файл**: `.claude/agents/support/estonian-translator.md`

**Специализация**:
- Перевод для Töötukassa грантов
- Официальный деловой эстонский язык
- Соответствие эстонским требованиям
- Культурная адаптация

**Использование**:
```javascript
Task("Estonian Translator", `
Перевести бизнес-план для Töötukassa:
- Executive summary на эстонский
- Use of €5,000 grant (детально)
- Стиль: Официальный, профессиональный
- Соответствие: Töötukassa requirements
`, "coder")
```

**Ключевые возможности**:
- Официальная эстонская терминология
- Töötukassa compliance checklist
- Эстонская бизнес-культура (минимализм, факты)
- Правильные падежи и грамматика

---

## 📋 Типичные Комбинации Агентов

### Minimal Team (4 агента, 30 минут)
Быстрый прототип бизнес-плана

```javascript
Task("Market Researcher", "Базовый анализ рынка", "researcher")
Task("Financial Analyst", "Простая финансовая модель", "coder")
Task("Executive Summary Writer", "Краткое описание", "coder")
Task("Document Formatter", "PDF документ", "coder")
```

**Результат**: Базовый бизнес-план (5-10 страниц)

---

### Standard Team (8 агентов, 45 минут)
Профессиональный бизнес-план

```javascript
Task("Market Researcher", "Полный анализ рынка", "researcher")
Task("Financial Analyst", "Детальная финансовая модель", "coder")
Task("Executive Summary Writer", "Executive summary + разделы", "coder")
Task("Marketing Strategist", "GTM стратегия", "planner")
Task("Risk Analyst", "SWOT + риски", "coder")
Task("Data Visualizer", "Профессиональные графики", "coder")
Task("Quality Reviewer", "Проверка качества", "reviewer")
Task("Document Formatter", "Print-ready PDF", "coder")
```

**Результат**: Полный бизнес-план (20-30 страниц)

---

### Premium Team (12 агентов, 60 минут)
Töötukassa Grant Application

```javascript
// Core Analysis
Task("Market Researcher", "Анализ эстонского рынка + конкуренты", "researcher")
Task("Financial Analyst", "3-year P&L + €5,000 breakdown", "coder")
Task("Executive Summary Writer", "Compelling executive summary", "coder")

// Strategy & Planning
Task("Marketing Strategist", "Freemium GTM стратегия", "planner")
Task("Business Model Designer", "SaaS business model", "coder")
Task("Operations Planner", "6-month implementation план", "coder")
Task("Risk Analyst", "SWOT + сценарии + митигация", "coder")

// Design & Quality
Task("Data Visualizer", "McKinsey-level визуализация", "coder")
Task("Quality Reviewer", "Full QA проверка", "reviewer")
Task("Estonian Translator", "Перевод для Töötukassa", "coder")
Task("Consistency Checker", "Проверка согласованности", "coder")
Task("Document Formatter", "Töötukassa-ready PDF", "coder")
```

**Результат**: Полный грант пакет Töötukassa (40-50 страниц)

---

### Investor Pitch Team (7 агентов, 45 минут)
Питч-дек для венчурных фондов

```javascript
Task("Market Researcher", "TAM/SAM/SOM + competitive matrix", "researcher")
Task("Financial Analyst", "Revenue projections + unit economics", "coder")
Task("Executive Summary Writer", "Slide copy + compelling narrative", "coder")
Task("Pitch Deck Creator", "10-slide investor deck", "coder")
Task("Data Visualizer", "Investor-grade визуалы", "coder")
Task("Marketing Strategist", "GTM + positioning слайды", "planner")
Task("Document Formatter", "PowerPoint + PDF", "coder")
```

**Результат**: Investor pitch deck (10-15 слайдов) + one-pager

---

### Multilingual Team (14 агентов, 75 минут)
Полный пакет на 3 языках (EN, RU, ET)

```javascript
// Создание контента (English)
Task("Market Researcher", "...", "researcher")
Task("Financial Analyst", "...", "coder")
Task("Executive Summary Writer", "...", "coder")
Task("Marketing Strategist", "...", "planner")
Task("Business Model Designer", "...", "coder")
Task("Operations Planner", "...", "coder")
Task("Risk Analyst", "...", "coder")
Task("Pitch Deck Creator", "...", "coder")
Task("Data Visualizer", "...", "coder")

// Quality & Consistency
Task("Quality Reviewer", "...", "reviewer")
Task("Consistency Checker", "...", "coder")

// Translation
Task("Russian Translator", "Перевод всех ключевых разделов", "coder")
Task("Estonian Translator", "Töötukassa sections", "coder")
Task("Document Formatter", "3 языковые версии PDF", "coder")
```

**Результат**:
- Business Plan EN (40 стр)
- Business Plan RU (40 стр)
- Töötukassa Grant Application ET (30 стр)

---

## 🚀 Use Case Mapping

### Я хочу создать... → Используй эти агенты

#### Töötukassa Grant (€5,000)
**Цель**: Получить грант от Töötukassa

**Обязательные агенты (7)**:
1. Market Researcher
2. Financial Analyst
3. Executive Summary Writer
4. Operations Planner
5. Risk Analyst
6. Estonian Translator
7. Document Formatter

**Опциональные (3)**:
- Marketing Strategist
- Data Visualizer
- Quality Reviewer

**Время**: 60 минут
**Результат**: Töötukassa-ready application (ET + EN)

---

#### Investor Pitch Deck
**Цель**: Привлечь инвестиции (Pre-Seed/Seed)

**Обязательные агенты (6)**:
1. Market Researcher
2. Financial Analyst
3. Pitch Deck Creator
4. Data Visualizer
5. Marketing Strategist
6. Document Formatter

**Опциональные (2)**:
- Executive Summary Writer (one-pager)
- Russian Translator (для русских инвесторов)

**Время**: 45 минут
**Результат**: 10-15 slide deck + one-pager

---

#### Business Plan для Стартапа
**Цель**: Полный стратегический бизнес-план

**Обязательные агенты (9)**:
1. Market Researcher
2. Financial Analyst
3. Executive Summary Writer
4. Marketing Strategist
5. Business Model Designer
6. Operations Planner
7. Risk Analyst
8. Data Visualizer
9. Document Formatter

**Опциональные (3)**:
- Pitch Deck Creator
- Quality Reviewer
- Consistency Checker

**Время**: 75 минут
**Результат**: Comprehensive business plan (40-60 стр)

---

#### Financial Model
**Цель**: Детальная финансовая модель (Excel)

**Обязательные агенты (3)**:
1. Financial Analyst
2. Data Visualizer
3. Quality Reviewer

**Опциональные (1)**:
- Russian Translator (перевод sheet names)

**Время**: 30 минут
**Результат**: Excel модель с P&L, cash flow, unit economics

---

#### Multilingual Package
**Цель**: Документы на нескольких языках

**Обязательные агенты (5)**:
1. Executive Summary Writer
2. Financial Analyst
3. Russian Translator
4. Estonian Translator
5. Document Formatter

**Опциональные (2)**:
- Quality Reviewer
- Glossary Manager

**Время**: 60 минут
**Результат**: Business plan на 2-3 языках

---

## 📁 Структура Файлов

### Директории агентов

```
.claude/agents/
├── BUSINESS-PLAN-AGENTS.md          # Этот документ
├── README.md                         # SPARC система (54 агента)
├── INDEX.md                          # SPARC индекс
├── WORKFLOW-GUIDE.md                 # Workflows для бизнес-планов
├── DELIVERY-SUMMARY.md               # Summary доставки
│
├── core/                             # 9 основных агентов
│   ├── business-model-designer.md
│   ├── data-visualizer.md
│   ├── executive-summary-writer.md
│   ├── financial-analyst.md
│   ├── market-researcher.md
│   ├── marketing-strategist.md
│   ├── operations-planner.md
│   ├── pitch-deck-creator.md
│   └── risk-analyst.md
│
└── support/                          # 7 поддерживающих агентов
    ├── consistency-checker.md
    ├── cross-reference-linker.md
    ├── document-formatter.md
    ├── glossary-manager.md
    ├── quality-reviewer.md
    ├── russian-translator.md         ✨ NEW
    └── estonian-translator.md        ✨ NEW
```

---

## ⚡ Quick Start Examples

### Example 1: Töötukassa Grant в 5 шагов

```javascript
// ШАГ 1: Параллельный анализ (20 минут)
Task("Market Researcher", "Эстонский AI companion рынок", "researcher")
Task("Financial Analyst", "3-year model + €5,000 breakdown", "coder")
Task("Risk Analyst", "SWOT + scenarios", "coder")

// ШАГ 2: Стратегия и план (15 минут)
Task("Marketing Strategist", "Freemium GTM", "planner")
Task("Operations Planner", "6-month launch plan", "coder")

// ШАГ 3: Создание контента (10 минут)
Task("Executive Summary Writer", "Executive summary + key sections", "coder")
Task("Data Visualizer", "Charts + infographics", "coder")

// ШАГ 4: Перевод (10 минут)
Task("Estonian Translator", "Töötukassa sections на эстонский", "coder")

// ШАГ 5: Финализация (5 минут)
Task("Quality Reviewer", "Full QA", "reviewer")
Task("Document Formatter", "Töötukassa PDF", "coder")
```

**Общее время**: 60 минут
**Результат**: Готовый грант пакет

---

### Example 2: Investor Pitch Deck за 45 минут

```javascript
// Параллельная подготовка
Task("Market Researcher", "TAM/SAM/SOM visualization", "researcher")
Task("Financial Analyst", "Revenue projections charts", "coder")
Task("Marketing Strategist", "Competitive positioning", "planner")

// Создание презентации
Task("Pitch Deck Creator", "10-slide deck structure", "coder")
Task("Executive Summary Writer", "Slide copy + narrative", "coder")
Task("Data Visualizer", "Investor-grade visuals", "coder")

// Финализация
Task("Document Formatter", "PowerPoint + PDF", "coder")
```

---

## 🌍 Translation Workflows

### Russian Translation Workflow

```javascript
// ШАГ 1: Создать английскую версию
Task("Executive Summary Writer", "Create EN version", "coder")
Task("Financial Analyst", "Financial sections EN", "coder")
Task("Marketing Strategist", "GTM strategy EN", "planner")

// ШАГ 2: Перевести на русский
Task("Russian Translator", `
Перевести на русский:
- Executive summary
- Market analysis
- Financial projections
- GTM strategy
Стиль: Профессиональный деловой
Аудитория: Русскоязычные инвесторы
`, "coder")

// ШАГ 3: Quality check
Task("Quality Reviewer", "Check RU translation", "reviewer")
Task("Glossary Manager", "Create EN-RU glossary", "coder")

// ШАГ 4: Format
Task("Document Formatter", "Create bilingual PDF (EN + RU)", "coder")
```

**Результат**:
- Business Plan EN.pdf
- Business Plan RU.pdf
- Glossary EN-RU.md

---

### Estonian Translation Workflow (Töötukassa)

```javascript
// ШАГ 1: English version готов
// ШАГ 2: Перевести required sections

Task("Estonian Translator", `
Перевести для Töötukassa на эстонский:
- Executive summary (Kokkuvõte)
- Use of €5,000 grant (Toetuse kasutamine)
- Economic impact (Majanduslik mõju)
- Company description (Ettevõtte kirjeldus)

Стиль: Официальный деловой эстонский
Соответствие: Töötukassa requirements
Культура: Estonian business culture (минимализм, факты)
`, "coder")

// ШАГ 3: Compliance check
Task("Quality Reviewer", `
Проверить Töötukassa compliance:
- Все required sections переведены
- Официальная терминология
- Правильные падежи
- €5,000 breakdown детально
`, "reviewer")

// ШАГ 4: Format для подачи
Task("Document Formatter", `
Создать Töötukassa submission package:
- Business Plan ET.pdf (основной документ)
- Executive Summary Bilingual.pdf (EN + ET)
- Financial Model.xlsx
`, "coder")
```

**Результат**:
- Töötukassa Business Plan ET.pdf
- Executive Summary EN+ET.pdf
- Compliance Checklist.pdf

---

## 📊 Метрики Качества

### KPI для разных типов проектов

#### Töötukassa Grant
```markdown
УСПЕШНАЯ ПОДАЧА:
- Executive summary compelling: ✅
- Market size validated (3 sources): ✅
- Financial model realistic: ✅
- €5,000 breakdown детальный: ✅
- Estonian translation accurate: ✅
- All requirements met: ✅ (100%)
- Professional design: ✅ (McKinsey-level)
- 0 грамматических ошибок: ✅
```

#### Investor Pitch Deck
```markdown
INVESTOR-READY:
- Compelling hook (slide 1-2): ✅
- Clear problem/solution: ✅
- TAM > $1B: ✅
- Traction visible: ✅
- Team credible: ✅
- Ask clear: ✅
- Financials ambitious but realistic: ✅
- Design professional: ✅ (Y Combinator standard)
```

---

## 🛠️ Troubleshooting

### Проблема: Translation agents не используют глоссарий

**Решение**:
```javascript
// Сначала создать глоссарий
Task("Glossary Manager", `
Создать EN-RU-ET глоссарий:
- Все бизнес-термины
- Финансовые метрики
- Маркетинговая терминология
Сохранить: glossary-en-ru-et.md
`, "coder")

// Затем передать переводчикам
Task("Russian Translator", `
Использовать глоссарий: glossary-en-ru-et.md
Перевести: executive-summary.md
`, "coder")
```

---

### Проблема: Перевод звучит неестественно

**Решение**:
```javascript
Task("Russian Translator", `
Перевести с адаптацией:
- НЕ дословный перевод
- Естественный русский язык
- Профессиональный деловой стиль
- Сохранить тон оригинала
Проверить: прочитать вслух для естественности
`, "coder")

// QA проверка
Task("Quality Reviewer", `
Проверить перевод:
- Читабельность
- Естественность фраз
- Профессиональный тон
- Нет anglicisms
`, "reviewer")
```

---

## 📚 Дополнительные Ресурсы

### Документация агентов
- [Russian Translator](./support/russian-translator.md) - Подробные инструкции
- [Estonian Translator](./support/estonian-translator.md) - Töötukassa специфика
- [WORKFLOW-GUIDE.md](./WORKFLOW-GUIDE.md) - Детальные workflows
- [DELIVERY-SUMMARY.md](./DELIVERY-SUMMARY.md) - Обзор системы

### Примеры проектов
- AiPlace iFriend - Полный кейс Töötukassa grant
- SaaS Startup - Investor pitch deck example

---

## 🎯 Next Steps

1. **Выберите use case** из списка выше
2. **Определите команду агентов** (Minimal/Standard/Premium)
3. **Запустите агентов параллельно** (одно сообщение!)
4. **Мониторьте прогресс** через status commands
5. **Проверьте качество** с QA Reviewer
6. **Переведите** с Russian/Estonian Translator
7. **Финализируйте** с Document Formatter

---

**Версия**: 2.0.0
**Обновлено**: 2025-10-09
**Изменения**: Добавлены Russian Translator и Estonian Translator
**Статус**: ✅ Production Ready

---

**Помните**: Качественный бизнес-план = Правильные агенты + Чёткие инструкции + Параллельное выполнение + Multilingual Support! 🚀
