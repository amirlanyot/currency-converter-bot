# Telegram Currency Converter Bot (Python)

Telegram-бот для конвертации валют и просмотра обменного курса.
Поддерживает команды /convert и /help, выбор валют через кнопки, а также несколько языков (RU/EN/CN).

## Features
- Конвертация: `/convert 100 USD KZT`
- Просмотр курса без суммы: `USD KZT`
- Выбор валют кнопками: `/choice` (сначала базовая, потом целевая)
- /help с инструкцией
- Мультиязычность: /language_set (русский / english / chinese)
- Расширенный список валют (USD, EUR, KZT, RUB, CNY, GBP, JPY и др.)

## Tech Stack
- Python
- pyTelegramBotAPI (telebot)
- requests
- ExchangeRate-API (endpoint: latest/base)

## Setup
1) Установите зависимости:
```bash
pip install pyTelegramBotAPI requests
```

Вставьте токены в код:

Token — токен Telegram-бота (BotFather)

API_KEY — ключ ExchangeRate-API

Запуск:

python bot.py
Usage
/start — приветствие

/help — инструкция по использованию

/convert 100 USD KZT — конвертировать сумму

USD KZT — показать курс (1 USD = ... KZT)

/choice — выбрать валюты кнопками

/language_set — выбрать язык