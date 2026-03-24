# phishing_apple
# MyFirstSite

Небольшой веб-проект в стиле Apple: лендинг с прокруткой по секциям и отдельной страницей checkout.  
При отправке формы данные сохраняются на сервере в .txt файл с датой и временем в имени.

## Функционал

- Лендинг с несколькими секциями товаров
- Переход на страницу checkout.html
- Отправка данных через fetch на backend (Express)
- Автоматическое создание текстовых файлов в папке cards
- Локальный запуск через Node.js

## Технологии

- HTML / CSS / JavaScript
- Node.js
- Express

## Структура

- index.html — главная страница
- checkout.html — форма ввода данных
- server.js — backend и API
- cards/ — сохраненные .txt файлы
- package.json — зависимости и скрипты

## Запуск

```bash
npm install
npm start
