# Вступление

antichess_bot — телеграм бот с задачами по antichess. Основная отличие бота от похожих проектов — предоставить пользователям возможность сортировки задач по темам и дебютам.

# Установка и использование

Исходный код распространяется под [GPL-3.0](https://github.com/manfromfms/antipuzzles_bot?tab=GPL-3.0-1-ov-file) лицензией.

## Windows

Скачайте [архив проекта](https://github.com/manfromfms/antipuzzles_bot/archive/refs/heads/main.zip) или клонируйте в необходимой папке при помощи команды `git clone https://github.com/manfromfms/antipuzzles_bot`. Откройте корневую папку проекта на своем устройстве и выполните по очереди следующие команды:

```
python -m venv venv
./venv/Scripts/activate
pip isntall -r requirements.txt
```

Далее необходимо отредактировать переменные среды. Для этого переименуйте файл `.env_template` в `.env` и измените необходимые переменные в нем:
```.env
# Generator (для запуска в режиме генератора)
# Абсолютный путь до исходного файла движка (рекомендуется https://fairy-stockfish.github.io/download/#windows)
ffish_path="path to fairy stockfish or any other UCI engine that supports antichess"
# Число потоков, выделяемых движку (рекомендуется использовать на 1-2 потока меньше, чем есть у процессора)
ffish_Threads=10
# Размер оперативной памяти в Мб (не рекомендуется использовать больше 1024Мб)
ffish_Hash=1024 

# Bot (для запуска в режиме бота)
# Токен
telegram_token="your telegram token here"
```

Для запуска проекта в режиме генератора задач запустите `generator.bat`. Чтобы добавить новые задачи из `.pgn` файла, [перетащите и отпустите](https://ru.wikipedia.org/wiki/Drag-and-drop) этот файл на `generator.bat`. При повторном запуске анализ должен продолжиться, причем заново добавлять партии из `.pgn` файла не нужно.

(В разработке ⚠️) Для запуска проекта в режиме телеграм бота выполните команду `python bot.py`. 