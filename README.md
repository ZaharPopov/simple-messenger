[![Nuxt](https://img.shields.io/badge/Nuxt-3-green.svg)](https://nuxt.com/)
[![Socket.io](https://img.shields.io/badge/Socket.io-Real--time-blue.svg)](https://socket.io/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-green.svg)](https://www.mongodb.com/)
[![Tailwind](https://img.shields.io/badge/Tailwind-CSS-%2338B2AC.svg)](https://tailwindcss.com/)

# SimpleGram - Real-time Messenger

**SimpleGram** — это учебный веб-мессенджер с реальным временем, построенный на современном стеке технологий. Проект демонстрирует навыки работы с WebSockets, состоянием приложения и полноценным бэкендом.

## ✨ Возможности

- **💬 Real-time чат**: Мгновенная отправка и получение сообщений через WebSockets
- **👥 Список пользователей**: Динамическое обновление списка активных пользователей
- **🌙 Темная тема**: Полная поддержка светлой и темной темы с сохранением настроек
- **💾 Сохранение истории**: Все сообщения сохраняются в MongoDB и кешируются локально

## 🛠 Стек технологий

- **Frontend**: Nuxt 3, Vue 3, Pinia (состояние), Tailwind CSS
- **Backend**: Nuxt Server Routes, Nitro
- **Real-time**: Socket.io, Engine.io
- **Database**: MongoDB с Mongoose ODM
- **Стилизация**: Tailwind CSS с кастомными темами

## 🚀 Быстрый старт

### Предварительные требования

- Node.js 18+ 
- MongoDB (локально или облачная версия)
- npm или yarn

### Установка и запуск

1. **Клонируйте репозиторий**:
git clone https://github.com/ZaharPopov/simple-messenger.git
cd simple-messenger

### 2. Установка зависимостей

npm install

### 3. Настройка переменных

Создайте .env файл в корне проекта

Переменные:
MONGODB_URI="mongodb://localhost:27017/chat"

### 4. Запуск проекта

npm run dev

---

## 💡 Для рекрутеров и разработчиков

Этот проект показывает что я могу:

- **Самостоятельно изучать** и применять новые технологии
- **Архитектурно мыслить** — проект имеет четкую структуру
- **Решать комплексные задачи** — от работы с БД до работы с реальным временем
- **Писать читаемый код** с соблюдением базовых принципов
- **Работать с документацией** и интегрировать сторонние сервисы