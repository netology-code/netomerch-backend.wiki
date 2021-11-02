# Введение

Сделано на основе:

1. https://matakov.com/udalennyj-deploj-s-pomoshhyu-docker-compose-na-github-actions/

2. https://github.com/artrey/web-chat/blob/master/.github/workflows/ci.yml

## Чем хорош этот workflow?

Для его работы нам достаточно только доступа на удаленную машину с правом запускать docker-compose. Не надо создавать никаких файлов или папок на ней, можно даже вообще к ней не подключаться. 

При смене сервера достаточно поменять SSH_SERVER, SSH_USER, SSH_KEY в секретах, и все будет разворачиваться на новом.

# Разбираем workflow

```
name: dev_deploy

on:
  pull_request:
    types: [ closed ]
    branches: [ dev ]
###########
# Запускается только при закрытом пул-реквесте в дев

jobs:
  deploy:
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest
###########
# Проверяем, что пр не просто закрыт, а смерджен

    steps:
      - name: Checkout
        uses: actions/checkout@v2
###########
# этот экшн передает содержимое репозитория в виртуалку

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v1
###########
# устанавливаем докер в виртуалку

      - name: Login to DockerHub
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ github.token }}
###########
# логинимся в ghcr.io

      - name: Build and push
        uses: docker/build-push-action@v2
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:dev
###########
# собираем и отправляем докер образ

      - name: Setup SSH
        uses: kielabokkie/ssh-key-and-known-hosts-action@v1
        with:
          ssh-private-key: ${{ secrets.SSH_KEY }}
          ssh-host: ${{ secrets.SSH_SERVER }}
###########
# этот экшн для добавления нашего сервера в known-hosts - это необходимо 
# для дальнейшего подключения к нему с помощью докера

      - name: Setup python
        uses: actions/setup-python@v2
###########
# устанавливаем питон в виртуалку

      - name: Pull and restart
        run: |
          cd ${{ github.workspace }}/deploy-dev
###########
# переходим в папку с проектом

          sudo pip install docker-compose
###########
# устанавливаем docker-compose в виртуалке

          export SECRET_KEY=$(cat /dev/urandom | tr -dc 'a-zA-Z0-9' | fold -w 32 | head -n 1)
###########
# генерируем SECRET_KEY для джанго и кладем его в переменные среды

          export REPO_NAME=${{ github.repository }}
###########
# кладем название репозитория в переменные среды для docker-compose
           

          docker context create remote --docker "host=ssh://${{ secrets.SSH_USER }}@${{ secrets.SSH_SERVER}}"
###########
# Магия! Создаем контекст для докера, в котором подключаемся к удаленному серверу (нашему VPS)

          docker context use remote
###########
# говорим докеру, что следующие команды надо выполнять на удаленном сервере

          docker pull ghcr.io/${{ github.repository }}:dev
###########
# тащим свежий образ

          docker-compose --context remote down
###########
# останавливаем docker-compose на удаленном сервере

          docker-compose --context remote up -d
###########
# там же запускаем

          for image in $(docker image ls| grep none|awk '{print $3}' | cat) ; do docker image rm "$image"; done
###########
# эта команда удалит старые образы с версией вида <none>
```

# Файлы в deploy-dev

## docker-compose.yml

```
version: '3.7'

services:
  db-postgres:
    image: postgres:11.0-alpine
    env_file:
      - docker-compose.env
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    hostname: db-postgres

  api:
    image: ghcr.io/${REPO_NAME}:dev
    env_file:
      - docker-compose.env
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

## docker-compose.env

```
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=netomerch
DB_ENGINE=django.db.backends.postgresql_psycopg2
DB_NAME=${POSTGRES_DB}
DB_USER=${POSTGRES_USER}
DB_PASSWORD=${POSTGRES_PASSWORD}
DB_HOST=db-postgres
DB_PORT=5432
SECRET_KEY=${SECRET_KEY}
DEBUG=1
```
