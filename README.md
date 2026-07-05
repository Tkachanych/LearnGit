# Git для банковских аналитиков

Обучающий проект для банковских аналитиков, которые хотят освоить систему контроля версий Git.

## Структура проекта

```
d:/Projects/git/
├── plans/
│   └── git-training-plan.md          # План проекта
├── dataset/
│   └── bank_transactions.csv         # Датасет для тренировки (100 транзакций)
├── presentation/
│   └── index.html                    # HTML-презентация (10 слайдов)
└── README.md                         # Описание проекта
```

## Датасет

Файл [`dataset/bank_transactions.csv`](dataset/bank_transactions.csv) содержит 100 синтетических банковских транзакций со следующими колонками:

| Колонка | Описание |
|---------|----------|
| `transaction_id` | Уникальный ID транзакции |
| `date` | Дата транзакции |
| `time` | Время транзакции |
| `client_id` | ID клиента |
| `client_name` | ФИО клиента |
| `account_number` | Номер счета |
| `transaction_type` | Тип (пополнение/списание/перевод) |
| `amount` | Сумма |
| `currency` | Валюта (RUB/USD/EUR) |
| `description` | Описание транзакции |
| `status` | Статус (completed/pending/failed) |

## Презентация

HTML-презентация [`presentation/index.html`](presentation/index.html) содержит 10 слайдов:

1. **Титульный слайд** — Git для банковских аналитиков
2. **Что такое Git?** — основные понятия и преимущества
3. **Установка и настройка** — git config
4. **Первые шаги** — git init, add, commit
5. **Просмотр истории** — git log, git status
6. **Ветвление** — git branch, git checkout
7. **Удалённый репозиторий** — git remote, push, pull, fetch
8. **Пошаговый сценарий практики** — 3 шага для закрепления навыков
9. **Полезные советы** — best practices, .gitignore
10. **Вопросы и ресурсы** — шпаргалка, ссылки

### Как открыть презентацию

Просто откройте файл `presentation/index.html` в любом современном браузере.

**Навигация:**
- Кнопки «Назад» / «Далее» внизу экрана
- Точки-индикаторы для перехода к любому слайду
- Клавиши ← → (стрелки) для переключения
- Свайп на touch-экранах

## Пошаговый сценарий для тренировки

### Шаг 1: Настройка Git
```bash
git config --global user.name "Ваше Имя"
git config --global user.email "ваша@почта.ru"
```

### Шаг 2: Создание репозитория и первый коммит
```bash
mkdir bank-analysis
cd bank-analysis
git init
# Скопируйте bank_transactions.csv в папку bank-analysis
git add bank_transactions.csv
git commit -m "Initial commit: add bank transactions dataset"
```

### Шаг 3: Работа с ветками
```bash
git checkout -b feature/amount-analysis
# Откройте CSV и добавьте колонку amount_category
git add bank_transactions.csv
git commit -m "Add amount_category column for transaction analysis"
git checkout main
git log --oneline --all --graph
```

## Требования

- Установленный Git (скачать: https://git-scm.com/downloads)
- Любой современный браузер для презентации
- Текстовый редактор (VS Code, Notepad++ и т.д.)