# API Yatube

## Описание

Проект **API Yatube** представляет собой бэкенд для социальной сети блогов. Он предоставляет REST API для управления публикациями, комментариями, группами и подписками. Проект реализован на Django Rest Framework (DRF) с использованием JWT-аутентификации.

Основные возможности:

- Просмотр, создание, редактирование и удаление постов.
- Просмотр и добавление комментариев к постам.
- Просмотр списка групп и информации о конкретной группе.
- Система подписок на авторов (модель `Follow`).
- Поиск по подпискам через параметр `search`.
- Права доступа: неаутентифицированные пользователи имеют доступ только на чтение; аутентифицированные могут редактировать и удалять свой контент, а также управлять подписками.

Документация API доступна после запуска проекта по адресу `http://127.0.0.1:8000/redoc/`.

## Установка

1. Клонируйте репозиторий и перейдите в него:

```bash
git clone https://github.com/your-username/api-final-yatube-ad.git
cd api-final-yatube-ad
```

2. Создайте и активируйте виртуальное окружение:

```bash
python3 -m venv venv
source venv/bin/activate  # Для Windows: venv\Scripts\activate
```
3. Установите зависимости:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

4. Выполните миграции:

```bash
python3 manage.py migrate
```

5. Запустите сервер разработки:

```bash
python3 manage.py runserver
```
Теперь API доступен по адресу http://127.0.0.1:8000/.

## Примеры запросов
### Получение списка всех постов (GET)
http
GET /api/v1/posts/

Ответ:

json
{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 1,
      "author": "username",
      "text": "Текст поста",
      "pub_date": "2025-04-02T12:00:00Z",
      "image": null,
      "group": null
    }
  ]
}

### Создание нового поста (POST) – требуется JWT токен
http
POST /api/v1/posts/
Authorization: Bearer <your_token>
Content-Type: application/json

{
  "text": "Мой первый пост!",
  "group": 1
}

### Получение подписок пользователя (GET)
http
GET /api/v1/follow/
Authorization: Bearer <your_token>

Ответ:

json
[
  {
    "user": "current_user",
    "following": "another_user"
  }
]

### Подписка на пользователя (POST)
http
POST /api/v1/follow/
Authorization: Bearer <your_token>
Content-Type: application/json

{
  "following": "username_to_follow"
}
