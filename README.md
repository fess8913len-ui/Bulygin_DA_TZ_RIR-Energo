# Отчёт по выполнению практического задания
## Этап 1
Задание выполнял в Proxmox VE с использованием  Ansible для настройки и развёртывания приложения.
Изначально поставил CentOS Stream release 9 на все три машины с одинаковым паролем разрешив вход root по ssh.
Задал базовые настройки для использования ansible
```ini
#ansible.cfg
[defaults]
host_key_checking = False
private_key_file = ~/.ssh/foryandex
remote_user = user
inventory = ./hosts.ini
```

```ini
#hosts.ini
[vm-app]
192.168.21.20
[vm-www-db]
192.168.21.21
[vm-mongodb]
192.168.21.22
```
После чего применил плейбук `add_user.yml`
Он на всех машинах создал учетную запись user ключ для неё. Ввёл запрет на вход по паролю и доступ под учётной записью root.
## Скриншот где видно что под рутом не пускает
![скриншот веб-страницы](image/no_root_login.JPG)

для базовых настроек для каждой из машин я сделал отдельные плейбуки
`vm-app/01-base.yml`
`vm-www-db/01-base-setting.yaml `
`vm-mongodb/01-base-setting.yaml` 
Отличаются настройками файервола. Так же для vm-app для сборки ставится отдельно бинарник докера и создается симлинк  /usr/local/bin/docker-compose. Так как в make используется старая версия синтаксиса docker-compose с дефисовм. В современных же системах из коробки синтакис идёт с пробелом.
В процессе User Добавлен в группу docker.



# Этап 2: Сборка и запуск Reaction Commerce (build-reaction.yml)
Цель: клонировать проект, настроить переменные окружения и запустить контейнеры.

Выполненные задачи:

Для задачи создан плейбук `vm-app/02-build.yml` который клонирует репозиторий, запускает процесс сборки, правит .env файлы. 
В .env на данном этапе указан Ip адрес машины vm-app который заполняется из hosts.ini.
Перезапускаются контейнеры для применения изменений.
Выводится список запущенных контейнеров.
Результат: приложение запущено и доступно по портам 3000 (API), 4000 (магазин), 4080 (админ-панель).
## Скриншот с запущенной админкой и товаром в магазине
![скриншот веб-страницы](image/admin.JPG)
![скриншот веб-страницы](image/shop.JPG)
Автоматический запуск контейнеров при перезагрузке обеспечен через systemd:
Создается плейбуком vm-app/03-add-startup.yml

```bash
[Service]
Type=oneshot
RemainAfterExit=yes
User=user
Group=docker
WorkingDirectory=/home/user/reaction-development-platform
ExecStart=/usr/bin/make start
ExecStop=/usr/bin/make stop
```

Так же автозагрузку можно реализовать добавив задачу в cron

```bash
@reboot sleep 30 && cd /home/user/reaction-development-platform && /usr/bin/make start
```
Добавление параметра `restart: always` в секции сервисов `docker-compose.yml`

## Сохранение данных базы данных
База данных в проекте изнчально сохраняются не внутри контейнера.
В проекте используется Docker volume для персистентного хранения данных MongoDB:
В файле `reaction/docker-compose.yml` указано.
```yaml
# reaction/docker-compose.yml
volumes:
  mongo-db4:
    driver: local

services:
  mongo:
    volumes:
      - mongo-db4:/data/db
```
Это обеспечивает сохранность данных независимо от остановки и перезапуска контейнеров.
Удаление данных произойдёт только при выполнени  `make clean`


# Этап 3 добавление vm-www-db.

Для создания контейнера с mongodb служит плейбук `vm-www-db/02-mongodb-setup.yml`
Он создаст Dockerfile
```yaml
FROM centos:7

RUN sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*.repo && \
    sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*.repo

RUN cat > /etc/yum.repos.d/mongodb-org-4.4.repo << 'EOF'
[mongodb-org-4.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/7/mongodb-org/4.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.4.asc
EOF

RUN yum install -y mongodb-org && \
    yum clean all

RUN mkdir -p /data/db && \
    chown -R mongod:mongod /data/db

RUN sed -i 's/bindIp: 127.0.0.1/bindIp: 0.0.0.0/' /etc/mongod.conf

EXPOSE 27017

CMD ["mongod", "--config", "/etc/mongod.conf", "--replSet", "rs0"]
```
и docker-compose
```yaml
services:
  mongodb:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:
    driver: local
```
## Скриншот с списокм баз пустой MongoDB
![скриншот веб-страницы](image/mongo_cleadDB.JPG)
Проксирование делаю с использованием тестового домена reaction.local
- `admin.reaction.local` → административная панель
- `reaction.local` → магазин
- `api.reaction.local` → GraphQL API
реализовано в плейбуке vm-www-db/03-nginx.yaml
Запуск сформировал следующие конфиги
```conf
###/etc/nginx/nginx.conf


user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    tcp_nodelay         on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    include /etc/nginx/conf.d/*.conf;
}
```

```conf
 ###cat /etc/nginx/conf.d/reaction.conf
# Health check endpoint
server {
    listen 80 default_server;
    server_name _;

    location /ping {
        access_log off;
        return 200 "OK\n";
        add_header Content-Type text/plain;
    }

    location / {
        return 404;
    }
}

# Storefront (магазин) - reaction.local
server {
    listen 80;
    server_name reaction.local;

    location / {
        proxy_pass http://192.168.21.20:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

# Админка - admin.reaction.local
server {
    listen 80;
    server_name admin.reaction.local;

    proxy_buffer_size 256k;
    proxy_buffers 8 512k;
    proxy_busy_buffers_size 512k;

    location / {
        proxy_pass http://192.168.21.20:4080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_buffer_size 256k;
        proxy_buffers 8 512k;
        proxy_busy_buffers_size 512k;
        proxy_hide_header Content-Security-Policy;
    }
}

# GraphQL API - api.reaction.local
server {
    listen 80;
    server_name api.reaction.local;

    location /graphql {
        proxy_pass http://192.168.21.20:3000/graphql;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location / {
        return 404;
    }
}
```

## Скриншот с запущенной админкой и товаром в магазине открытыми через прокси
![скриншот веб-страницы](image/admin_proxy.JPG)
![скриншот веб-страницы](image/shop_proxy.JPG)
### Особенности конфигурации

1. Для работы через прокси в одной сети достаточно настроить nginx и прописать домены в `/etc/hosts`
2. При развёртывании в реальной среде необходимо:
   - Настроить DNS-записи для доменов
   - Обновить `.env` файлы всех сервисов, указав правильные URL
   - Переопубликовать каталог товаров после смены URL API
3. Административная панель на Meteor требует особого внимания при проксировании из-за генерации абсолютных путей
	
## Перенос MongoDB
Перенос базы данных выполнен с использованием Ansible плейбука `05-move-db.yml`:
1. **Экспорт** данных из контейнера MongoDB на VM-app
2. **Архивация** и копирование дампа на VM-www-db
3. **Импорт** данных в контейнер MongoDB на VM-www-db
4. **Обновление** переменных `MONGO_URL` и `MONGO_OPLOG_URL` в `.env` файлах API и админки
5. **Перезапуск** контейнеров

# Результат

- Данные успешно перенесены
- Приложение работает с новой базой данных
- Старая MongoDB на VM-app может быть остановлена
проверить можно создав новый продукт и выполнив запросы к субд 
`docker exec reaction-mongo-1 mongo reaction --eval "db.Products.count()"` на vm-app
d`ocker exec mongodb mongo reaction --eval "db.Products.count()"` и на vm-www-db
Пример результата
```bash
[user@vm-app reaction-development-platform]$ docker exec reaction-mongo-1 mongo reaction --eval "db.Products.count()"
MongoDB shell version v4.2.0
connecting to: mongodb://127.0.0.1:27017/reaction?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("cdbad5db-9e7c-4717-a49b-e71bdb0bcea9") }
MongoDB server version: 4.2.0
4
[user@vm-www-db ~]$ docker exec mongodb mongo reaction --eval "db.Products.count()"
MongoDB shell version v4.4.30
connecting to: mongodb://127.0.0.1:27017/reaction?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("911e2ecf-53e9-4d27-96aa-42fb5774913e") }
MongoDB server version: 4.4.30
6


```
После переноса БД на VM-www-db (192.168.21.21):
В .env файлах на VM-app указан новый адрес БД:
```bash
MONGO_URL=mongodb://192.168.21.21:27017/reaction
MONGO_OPLOG_URL=mongodb://192.168.21.21:27017/local
```
На VM-www-db порт 27017 проброшен из контейнера на хост:

Схема: Приложение → TCP/IP → VM-www-db:27017 → Docker → контейнер MongoDB
## Настройка ssl
Выпускаем сертификат на vm-www-db
```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/reaction.key \
  -out /etc/nginx/ssl/reaction.crt \
  -subj "/C=RU/ST=Moscow/L=Moscow/O=Reaction/CN=reaction.local"
```
и правим конфиг nginx к слудующему виду
```config
# HTTP → HTTPS редирект
server {
    listen 80;
    server_name reaction.local admin.reaction.local api.reaction.local;
    return 301 https://$server_name$request_uri;
}

# HTTPS конфигурация для всех сервисов
server {
    listen 443 ssl http2;
    server_name reaction.local;

    ssl_certificate /etc/nginx/ssl/reaction.crt;
    ssl_certificate_key /etc/nginx/ssl/reaction.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://192.168.21.20:4000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}

server {
    listen 443 ssl http2;
    server_name admin.reaction.local;

    ssl_certificate /etc/nginx/ssl/reaction.crt;
    ssl_certificate_key /etc/nginx/ssl/reaction.key;

    location / {
        proxy_pass http://192.168.21.20:4080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_buffer_size 256k;
        proxy_buffers 8 512k;
        proxy_busy_buffers_size 512k;
        proxy_hide_header Content-Security-Policy;
    }
}

server {
    listen 443 ssl http2;
    server_name api.reaction.local;

    ssl_certificate /etc/nginx/ssl/reaction.crt;
    ssl_certificate_key /etc/nginx/ssl/reaction.key;

    location /graphql {
        proxy_pass http://192.168.21.20:3000/graphql;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        return 404;
    }
}
```
## Скриншот страницы с сертификатом
![скриншот веб-страницы](image/ssl.JPG)

## Ротация логов. 
Для минимальной ротации и хранения логов в существующие `docker-compose.yml` файлы добавлена секция `logging`:
```yml
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        tag: "storefront"
```

файлы будут хранится /var/lib/docker/containers/{id_контейнера}/{id_контейнера}-json.log
Ротация
При достижении размера 10 МБ Docker автоматически создаёт новый файл лога и удаляет старые, оставляя не более 3 файлов.

Для сервисов по типу Mongodb можно указать отдельный volume для записи логов и опцию вывода логов
```yml
mongo:
  image: mongo:4.2.0
  command: mongod --oplogSize 128 --replSet rs0 --storageEngine=wiredTiger --logpath /var/log/mongodb/mongod.log --logappend
  volumes:
    - mongo-db4:/data/db
    - /var/log/reaction/mongodb:/var/log/mongodb	
```
Для долговременного хранения логов на хосте можно добавить отдельный volume, однако в этом случае потребуется дополнительная настройка ротации (например, через logrotate).
Файл с логами может быть передан в Filebeat для дальнейшей отправки в стек ELK (Elasticsearch, Logstash, Kibana).


## Анализ нагрузки

Для базового анализа на host можно использовать top.
ss -tunap для просмотра числа активных соединений.
df -hT анализ свободного места по разделам
free -h использование RAM и SWAP

Для детального мониторинга ресурсов Docker-контейнеров используется **cAdvisor** (Container Advisor) от Google.

### mongodb replicaset 
Для vm-app и vm-mongodb берем конфигурационные файлы аналогичные тем что создаёт плейбук `vm-www-db/02-mongodb-setup.yml`. Можно и его применить но в нём указано создани репликасет. Который был нужен для работы субд с бакендом.
Подключаемся к рабочей субд
Выполняем
```yml
cfg = rs.conf()
cfg.members = [
  { _id: 0, host: "192.168.21.20:27017" },
  { _id: 1, host: "192.168.21.21:27017" },
  { _id: 2, host: "192.168.21.22:27017" }
]
rs.reconfig(cfg, {force: true})

// Проверить статус
rs.status()
```

Выполняю на primary
```yml
  "members" : [
                {
                        "_id" : 1,
                        "name" : "192.168.21.21:27017",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 792,
                        "optime" : {
                                "ts" : Timestamp(1777985367, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1777985367, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:49:27Z"),
                        "optimeDurableDate" : ISODate("2026-05-05T12:49:27Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "lastHeartbeat" : ISODate("2026-05-05T12:49:36.674Z"),
                        "lastHeartbeatRecv" : ISODate("2026-05-05T12:49:37.755Z"),
                        "pingMs" : NumberLong(1),
                        "lastHeartbeatMessage" : "",
                        "syncSourceHost" : "192.168.21.22:27017",
                        "syncSourceId" : 2,
                        "infoMessage" : "",
                        "configVersion" : 64046,
                        "configTerm" : 1
                },
                {
                        "_id" : 2,
                        "name" : "192.168.21.22:27017",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 2400,
                        "optime" : {
                                "ts" : Timestamp(1777985377, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:49:37Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "syncSourceHost" : "",
                        "syncSourceId" : -1,
                        "infoMessage" : "",
                        "electionTime" : Timestamp(1777982997, 2),
                        "electionDate" : ISODate("2026-05-05T12:09:57Z"),
                        "configVersion" : 64046,
                        "configTerm" : 1,
                        "self" : true,
                        "lastHeartbeatMessage" : ""
                },
                {
                        "_id" : 3,
                        "name" : "192.168.21.20:27017",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 220,
                        "optime" : {
                                "ts" : Timestamp(1777985377, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1777985377, 1),
                                "t" : NumberLong(1)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:49:37Z"),
                        "optimeDurableDate" : ISODate("2026-05-05T12:49:37Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:49:37.059Z"),
                        "lastHeartbeat" : ISODate("2026-05-05T12:49:38.607Z"),
                        "lastHeartbeatRecv" : ISODate("2026-05-05T12:49:38.185Z"),
                        "pingMs" : NumberLong(1),
                        "lastHeartbeatMessage" : "",
                        "syncSourceHost" : "192.168.21.21:27017",
                        "syncSourceId" : 1,
                        "infoMessage" : "",
                        "configVersion" : 64046,
                        "configTerm" : 1
                }
        ],
        "ok" : 1,
        "$clusterTime" : {
                "clusterTime" : Timestamp(1777985377, 1),
                "signature" : {
                        "hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
                        "keyId" : NumberLong(0)
                }
        },
        "operationTime" : Timestamp(1777985377, 1)
}

```
Принудительно понижаю rs.stepDown()
получаю вывод
```yml
{
        "ok" : 1,
        "$clusterTime" : {
                "clusterTime" : Timestamp(1777985467, 1),
                "signature" : {
                        "hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
                        "keyId" : NumberLong(0)
                }
        },
        "operationTime" : Timestamp(1777985467, 1)
}
```
Делаю запрос статуса
```yml
 rs.status()
  "members" : [
                {
                        "_id" : 1,
                        "name" : "192.168.21.21:27017",
                        "health" : 1,
                        "state" : 1,
                        "stateStr" : "PRIMARY",
                        "uptime" : 950,
                        "optime" : {
                                "ts" : Timestamp(1777985525, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1777985525, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:52:05Z"),
                        "optimeDurableDate" : ISODate("2026-05-05T12:52:05Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:52:05.779Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:52:05.779Z"),
                        "lastHeartbeat" : ISODate("2026-05-05T12:52:14.856Z"),
                        "lastHeartbeatRecv" : ISODate("2026-05-05T12:52:15.824Z"),
                        "pingMs" : NumberLong(1),
                        "lastHeartbeatMessage" : "",
                        "syncSourceHost" : "",
                        "syncSourceId" : -1,
                        "infoMessage" : "",
                        "electionTime" : Timestamp(1777985475, 1),
                        "electionDate" : ISODate("2026-05-05T12:51:15Z"),
                        "configVersion" : 64046,
                        "configTerm" : 2
                },
                {
                        "_id" : 2,
                        "name" : "192.168.21.22:27017",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 2557,
                        "optime" : {
                                "ts" : Timestamp(1777985535, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:52:15Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:52:15.780Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:52:15.780Z"),
                        "syncSourceHost" : "192.168.21.20:27017",
                        "syncSourceId" : 3,
                        "infoMessage" : "",
                        "configVersion" : 64046,
                        "configTerm" : 2,
                        "self" : true,
                        "lastHeartbeatMessage" : ""
                },
                {
                        "_id" : 3,
                        "name" : "192.168.21.20:27017",
                        "health" : 1,
                        "state" : 2,
                        "stateStr" : "SECONDARY",
                        "uptime" : 378,
                        "optime" : {
                                "ts" : Timestamp(1777985525, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDurable" : {
                                "ts" : Timestamp(1777985525, 1),
                                "t" : NumberLong(2)
                        },
                        "optimeDate" : ISODate("2026-05-05T12:52:05Z"),
                        "optimeDurableDate" : ISODate("2026-05-05T12:52:05Z"),
                        "lastAppliedWallTime" : ISODate("2026-05-05T12:52:05.779Z"),
                        "lastDurableWallTime" : ISODate("2026-05-05T12:52:05.779Z"),
                        "lastHeartbeat" : ISODate("2026-05-05T12:52:14.856Z"),
                        "lastHeartbeatRecv" : ISODate("2026-05-05T12:52:15.825Z"),
                        "pingMs" : NumberLong(0),
                        "lastHeartbeatMessage" : "",
                        "syncSourceHost" : "192.168.21.21:27017",
                        "syncSourceId" : 1,
                        "infoMessage" : "",
                        "configVersion" : 64046,
                        "configTerm" : 2
                }
        ],
        "ok" : 1,
        "$clusterTime" : {
                "clusterTime" : Timestamp(1777985535, 1),
                "signature" : {
                        "hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
                        "keyId" : NumberLong(0)
                }
        },
        "operationTime" : Timestamp(1777985535, 1)
}


```

### настройки файервала
В плейбуке `vm-www-db/01-base-setting.yaml` я базово задал список открытых и закрытых портов. но для более детальной настройки в среде centos и firewalld необходимо использовать rich-rules.
после плейбука в файкерволе у меня настройки

```bash
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens18
  sources:
  services: cockpit dhcpv6-client ssh
  ports: 22/tcp 80/tcp 443/tcp 27017/tcp
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```
Можно удалить порт 27017/tcp из базовых настроек и сделать для него более точное правило.
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.21.0/24" accept'
либо явно указывать какие порты доступны
firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.21.0/24" port port="27017" protocol="tcp" accept'
получится примерно такая конфигурация 
```bash
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: ens18
  sources:
  services: cockpit dhcpv6-client ssh
  ports: 22/tcp 80/tcp 443/tcp
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
        rule family="ipv4" source address="192.168.21.0/24" accept
```
Требование задания выполнено: доступ к VM-www-db разрешён только для портов HTTP, HTTPS и SSH, при этом доступность баз данных и приложений между ВМ обеспечена.

