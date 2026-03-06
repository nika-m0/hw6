ЗАМЕТКИ

config.py хранит настройки приложения: где находится постгрес и редис, отключение отслеживания изменений для экономии, ключ для подписи сессий и кукис

__init__.py фабрика приложения: создает фласк, загружает конфиг, бд, маршруты и таблицы

models.py модель пользователя: поля таблицы и преобразование в json

routes.py содержит crud-маршруты и декоратор для кеширования редис

blueprint это способ организации маршрутов в фласк, позволяющий группировать связанные эндпоинты вместе

docker-compose.yml оркестрирует контейнеры

dockerfile для сборки образа: копирует файлы, устанавливает зависимости, содержит команду для запуска gunicorn 

gunicorn это сервер который запускает приложение в режиме продакшена. поддерживает несколько потоков, может обрабатывать несколько запросов одновременно

wsgi.py точка входа для gunicorn: создание экземпляра приложения, активация сервера для разработки при прямом запуске

nginx.conf настраивает nginx как прокси-сервер: принимает запросы на порт 80, передает их на gunicorn и кеширует ответы

prometheus.yml конфигурация prometheus. указывает, откуда собирать метрики и как часто это делать

---

hw6 мониторинг 

запуск
docker-compose up -b

проверка приложения 
curl http://localhost/api/users

проверка nginx
curl http://localhost/nginx_status

метрики node exporter
curl http://localhost:9100/metrics

метрики nginx
curl http://localhost:9113/metrics

метрики postgres
curl http://localhost:9187/metrics

прометеус
http://localhost:9090/targets

графана 
http://localhost:3000


wrk -t8 -c400 -d30s http://localhost/api/users 
400 запросов 30 секунд


ПОЛЕЗНЫЕ МЕТРИКИ

nginx 

nginx_connections_active - сколько соединений обрабатываются сейчас

nginx_http_requests_total - кол-во запросов в секунду

состояния соединений
nginx_connections_reading - читает заголовки запросов
nginx_connections_writing - отправляет ответы
nginx_connections_waiting - ожидание

pg

pg_stat_database_numbackends (datname="flask_crud) - подлкючения к базе

pg_database_size_bytes - размер базы

хост

node_memory_MemFree_bytes - свободная память

node_cpu_seconds_total - cpu

---

запуск
docker-compose up --build

проверка через Nginx
curl -I http://localhost/api/users

первый запрос
curl http://localhost/api/users

второй запрос
curl -I http://localhost/api/users

проверка создания пользователя
curl -X POST http://localhost/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Тест Nginx","email":"nginx@example.com"}'

кеширование рэдис
docker exec -it flask_redis redis-cli KEYS "*"
