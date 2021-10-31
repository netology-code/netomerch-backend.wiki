# Введение

Сделано на основе:

1. https://matakov.com/kak-peredat-peremennye-okruzheniya-github-actions-secrets-na-udalennyj-server-dlya-docker-compose/

2. https://github.com/artrey/web-chat/blob/master/.github/workflows/ci.yml

# Разбираем workflow

```
name: ci

on:
  push:
    branches: [ dev ]
  pull_request:
    branches: [ dev ]
# запускаем при пуше, или при коммите пулл реквеста

jobs:
  dockerize:
    runs-on: ubuntu-latest
    steps:
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1

      - name: Login to ghcr.io
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{ secrets.REPO_LOGIN }}
          password: ${{ secrets.REPO_TOKEN }}
#логинимся на ghcr.io (Хаб образов dicker на GitHub)
 
      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:latest
# строим образ докер, пушим его на ghcr.io


      - name: executing remote ssh commands restart service
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_IP }}
          username: ${{ secrets.LOGIN }}
          key: ${{ secrets.SSH_KEY }}
# Подключаемся к нашему серверу

          script: |
            cd ~/netomerch-backend/dev
# Положил пока все в свою домашнюю папку
            
            echo DB_ENGINE=${{ secrets.DB_ENGINE }} > .env
            echo DB_NAME=${{ secrets.DB_NAME }} >> .env
            echo DB_USER=${{ secrets.DB_USER }} >> .env
            echo DB_PASSWORD=${{ secrets.DB_PASSWORD }} >> .env
            echo DB_HOST=${{ secrets.DB_HOST }} >> .env
            echo DB_PORT=${{ secrets.DB_PORT }} >> .env
            echo POSTGRES_USER=${{ secrets.DB_USER }} >> .env
            echo POSTGRES_PASSWORD=${{ secrets.DB_PASSOWRD }} >> .env
            echo POSTGRES_DB=${{ secrets.DB_NAME }} >> .env
            echo SECRET_KEY=${{ secrets.SECRET_KEY }} >> .env
            echo DEBUG=1 >> .env
# записываем переменные окружения для контейнеров в .env на сервере            

            export REPO=${{ github.repository }}
# передаем имя репозитория на сервер

            sh down.sh
# останавливаю docker-compose

            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/netomerch-backend:latest
# сливаю свежесобранный образ нашего приложения с докерхаба

            sh up.sh
# запускаю docker-compose

```

# Файлы на сервере

## docker-compose.yml

```
version: '3.7'

services:
  db-postgres:
    image: postgres:11.0-alpine
    env_file:
      - .env
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    hostname: db-postgres

  api:
    image: ghcr.io/${REPO}:latest
    env_file:
      - .env
    command: sh /netomerch-backend/run.sh
    depends_on:
      - db-postgres
    ports:
      - 8000:8000
    networks:
      - backend
    hostname: api

networks:
  backend:
    name: backend

volumes:
  pg-data:
```

## up.sh (Скрипт запуска docker-compose)

```
#!/bin/sh
docker-compose --env-file .env.dev up -d --force-recreate
```

## down.sh (Скрипт остановки docker-compose)

```
#!/bin/sh
docker-compose down
```
