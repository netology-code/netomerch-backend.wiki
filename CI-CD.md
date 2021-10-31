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

      - name: Login to DockerHub
        uses: docker/login-action@v1
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          push: true
          tags: mikeproalfamailru/netomerch-backend:latest

# строим образ докер, пушим его на hub.docker.com


      - name: executing remote ssh commands restart service
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.SERVER_IP }}
          username: ${{ secrets.LOGIN }}
          key: ${{ secrets.SSH_KEY }}
# Подключаемся к нашему серверу

          script: |
            cd ~/netomerch-backend
# Положил пока все в свою домашнюю папку

            sh down.sh
# останавливаю docker-compose

            docker pull ${{ secrets.DOCKERHUB_USERNAME }}/netomerch-backend:latest
# сливаю свежесобранный образ нашего приложения с докерхаба

            sh up.sh
# запускаю docker-compose

```