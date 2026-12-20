# Корневой репозиторий проекта “Планировщик задач”

# Репозитории микросервисов:
- [Frontend](https://github.com/blazing-band/task-tracker-frontend)
- [Backend](https://github.com/blazing-band/task-tracker-backend)
- [Summarization](https://github.com/blazing-band/task-tracker-summarization)

# deploy

Клонируйте репозиторий:
```bash
git clone https://gitlab.com/blazing-group1/cloud-file-storage.git
cd cloud-file-storage
```
Создайте .env файл. В файле .env.example указаны необходимые настройки для запуска проекта.

Запускаете docker контейнера для прода:
```bash
docker compose -f .\docker-compose.yml up -d 
```

Запускаете docker контейнера для разрабоки:
```bash
docker compose -f .\docker-compose.dev.yml up -d 
```
