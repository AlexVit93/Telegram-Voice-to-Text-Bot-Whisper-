# Telegram Voice-to-Text Bot (Whisper)

## Описание

Telegram-бот для транскрибации голосовых сообщений и аудиофайлов в текст с использованием модели OpenAI Whisper.

## Функционал

- Обработка голосовых сообщений (voice)
- Обработка аудиофайлов (audio)
- Конвертация аудио в WAV
- Распознавание речи через Whisper
- Возврат текста в Telegram

## Как работает

1. Пользователь отправляет голосовое или аудио
2. Бот скачивает файл во временную директорию
3. Конвертирует файл в WAV через pydub
4. Передаёт файл в Whisper
5. Отправляет результат пользователю

## Установка

### Клонирование проекта

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### Установка зависимостей

```bash
pip install python-telegram-bot openai-whisper pydub
```

### Установка ffmpeg

Windows:

```bash
choco install ffmpeg
```

Ubuntu:

```bash
sudo apt update && sudo apt install ffmpeg
```

## Конфигурация

Создать файл `config.py`:

```python
TOKEN_NUM = "YOUR_TELEGRAM_BOT_TOKEN"
```

## Запуск

```bash
python main.py
```

## Используемые технологии

- python-telegram-bot
- openai-whisper
- pydub
- ffmpeg
- tempfile
- logging

## Архитектура

Telegram → Bot → Download audio → Convert to wav → Whisper → Text response

## Ограничения

- Whisper base может работать медленно на CPU
- Требуется установленный ffmpeg
- Большие файлы обрабатываются дольше

## Возможные улучшения

- Использование более точных моделей Whisper (small/medium/large)
- Очередь задач (Redis / Celery)
- Ограничение длины аудио
- Кэширование результатов
- Docker-версия проекта
