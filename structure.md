crx2kindle/
  cmd/
    api/                      # HTTP сервер
      main.go
    worker/                   # воркеры очереди (конвертация)
      main.go

  internal/
    app/                      # wiring: сборка зависимостей, старт/стоп
      app.go
      config.go

    httpapi/                  # слой HTTP: роуты, handlers, dto, middleware
      router.go
      middleware.go
      handlers/
        jobs_create.go
        jobs_get.go
        jobs_result.go
      dto/
        requests.go
        responses.go

    domain/                   # бизнес-модель (без импорта инфраструктуры)
      job.go
      errors.go

    service/                  # use-cases: CreateJob, GetJob, BuildResult…
      job_service.go
      kindle_profiles.go
      validators.go

    storage/                  # хранение (интерфейсы + реализации)
      blob/
        blob.go               # интерфейс BlobStore
        localfs/
          localfs.go
        s3/                   # позже, необязательно
          s3.go
      db/
        db.go                 # интерфейсы репозиториев
        pg/
          pool.go
          jobs_repo.go
          files_repo.go

    queue/                    # очередь задач
      queue.go
      asynq/
        client.go
        worker.go
        tasks.go              # типы задач + payload

    convert/                  # “инфраструктурная” конвертация
      crx/
        extract.go            # CRX -> []ImageRef
      images/
        normalize.go          # exif rotate, decode/encode, resize
        sort.go               # natural sort
      pdf/
        build.go              # []ImageRef -> pdf
      epub/
        build.go              # []ImageRef -> epub

    ui/                       # web ui (templ)
      pages/
        home.templ
        job.templ
      static/                 # css/js (если надо)
      server.go               # отдача страниц + proxy в api (или напрямую)

  db/
    migrations/
      001_init.up.sql
      001_init.down.sql
    sqlc/
      schema.sql
      queries.sql
      sqlc.yaml

  deployments/
    docker-compose.yml
    Dockerfile.api
    Dockerfile.worker

  .env.example
  go.mod
  go.sum
  Makefile
  README.md
